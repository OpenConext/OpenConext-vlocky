# Vlocky Proof of Concept

## Context

Vlocky explores a successor to [OpenConext-engineblock](https://github.com/OpenConext/OpenConext-engineblock): one application with a modular architecture (a modular monolith) that brings together what is now spread over several components. The scope starts from the [MVP issue](https://github.com/OpenConext/OpenConext-vlocky/issues/9).

**The PoC must answer one question:** is a static, typed pipeline in plain Java simple enough to understand, and strong enough to handle a real login?

To find out, we will start by implementing some logins: 

1. SAML AuthnRequest in from EB (acting as SP), and SAML AuthnRequest out to the IdP service and back to EB, while processing the AuthnRequest and AuthnResponse through SAML dedicated module, transferring responsibility to the vlocky-core.
2. OIDC authorization call in, OIDC out to an OIDC OP, with again the code running through the core module.

## Architecture

The core is made up of interfaces and protocol-agnostic implementation. The core is not a proxy. It runs pipelines, and a login through an external identity provider is the first one.

```
 Service ──SAML──> [SAML boundary] ──┐                  ┌── [Attributes]
                                     ├──> PIPELINE ─────┼── [Policy]
 IdP/OP ──OIDC───> [OIDC boundary] ──┘   (core)    ├── [Release]
                                                        └── [Consent]
 ───────────── Kernel: tracing, metrics, configuration, paused logins ─────────────
```

| Part | Responsibility |
|---|---|
| **Boundary module** | Translates one protocol to and from domain concepts. The only place where SAML or OIDC exists. |
| **Pipeline** | Decides which module runs when. Plain Java. |
| **Module** | Does one job behind an explicit interface (port). Thin (calls an external API) or fat (does the work itself). |
| **Kernel** | Shared facilities. Contains no login logic. |

### Rules

These prevent event-driven chaos.

1. Only a boundary module starts or resumes a pipeline.
2. Only a pipeline calls modules. Modules never call each other, a pipeline or a boundary.
3. A pipeline never starts another pipeline.
4. A pipeline always ends by returning one outcome to the boundary that started it.
5. There are no internal events or message queues.

"Generic" means several small, explicit pipelines that share modules, such as an attribute query pipeline later. It does not mean one universal pipeline that can be configured to do anything. That would be a workflow engine which we want to avoid.

## The pipeline

A sketch, to show the level of complexity we aim for:

```java
Outcome start(AuthenticationRequest request) {
    Service service = services.find(request.serviceId());
    return pause(new AwaitingAuthentication(service), new Authenticate(service.identityProvider()));
}

Outcome resume(AwaitingAuthentication paused, AuthenticatedUser user) {
    GatheredAttributes gathered = attributes.gather(user, paused.service());
    Decision decision = policy.decide(new PolicyQuestion(paused.service(), gathered));
    if (decision instanceof Denied denied) return new Refused(denied.reason());

    ReleasedAttributes released = release.select(gathered, paused.service());
    if (consent.isNeeded(user.id(), released))
        return pause(new AwaitingConsent(paused.service(), user.id(), released), new AskConsent(released));
    return new Completed(released);
}

Outcome resume(AwaitingConsent paused, ConsentAnswer answer) { ... }
```

Note that `Outcome` will have to be defined by static-typed Java immutable records.

- **The order is code**, and the types enforce it. Consent needs `ReleasedAttributes`, which only the release module can produce, so asking consent too early does not compile.
- **A pause is a small record** holding only what the next part needs. Each pause has one `resume` method. No workflow engine is needed.
- **Outcomes are a closed set**: `Completed`, `Refused`, `Failed` or `NeedsUser`. The compiler checks that a boundary handles all of them.
- **Deterministic**: the same input and the same module answers give the same result. Time and random values come from the kernel, so tests can fix them.
- **Concurrency** exists only inside a gathering step: several attribute sources are queried at once on virtual threads. Results are merged in a fixed order, whichever answers first.

## Data

- **No global state object.** Each module receives a specific record and returns a specific record. What it does not receive, it cannot read. Records are immutable.
- **Typed values** such as `ServiceId`, `SubjectId` and `Email` instead of strings.
- **Attributes** come from a catalogue in code with typed keys, for example `attributes.get(EMAIL)`. There is no lookup by free text.
- **Protocol details stay in the boundary.** A SAML request ID or `RelayState` is stored by the SAML module for itself. The pipeline cannot open it.
- **Personal data** is masked when a value is logged.

*Consequence:* a new attribute is a code change and a release. That is the price of compile-time safety.

## Sessions

"Session" is used for three different things. We name them separately and avoid the word in code.

| Concept | Meaning | Lifetime | Found through | In PoC |
|---|---|---|---|---|
| **Paused login** | One login waiting for a user or an IdP | Minutes | One-time nonce in `state`, `RelayState` or URL | Yes |
| **User agent** | A known browser and its preferences | Long | Cookie, optional | Only as an extra check |
| **SSO session** | This user logged in there, then, this strongly | Hours | Cookie, optional | No |

If a cookie is missing, the user may lose convenience, but the login still works.

**Paused logins are stored in the shared database**, so any core instance can continue them. Sticky routing is then only an optimisation. For red/green deployments, the stored record carries a version, and a new release must be able to read the previous one.

**Nonces** are random (at least 128 bits), stored hashed, short-lived, usable once and replaced after every front-channel step.

### Security without a required cookie

The front channel must always be backed by a back channel. That helps, but does not cover everything:

- **OIDC to the IdP:** the code is exchanged over the back channel, with PKCE and `nonce`.
- **SAML to the service:** the common POST binding has no back channel. The Artifact binding does, but the service must support it.
- **Neither proves it is still the same browser.** An attacker can start a login and let a victim finish it. RFC 9700 requires OIDC `state` to be bound to the browser.

**Proposal:** set a small cookie per login that holds only a random secret.

| Cookie | Action |
|---|---|
| Present and correct | Continue |
| Present and wrong | Refuse |
| Missing | Show "You are logging in to *service*. Continue?" |

New nonces go only to the browser that completed the last step, so the attacker's copy stops working.

## Errors

| Kind | Example | Handling |
|---|---|---|
| Expected refusal | Policy denies, user declines | A normal outcome: `Refused` with a reason |
| Module unavailable | Attribute source times out | The pipeline states in code whether the step is required |
| Bug | Unexpected exception | Caught once by the kernel, gives `Failed` with a trace ID |

- Policy fails closed: no answer means no login.
- "Source unavailable" and "user has no such attribute" are different values, so policy can treat them differently.
- The boundary translates an outcome to its protocol, for example a SAML status or an OIDC error.

## Code, configuration and data

| Where | What | Checked |
|---|---|---|
| **Code** | Pipeline order, modules, attribute catalogue, outcomes | At compile time |
| **Configuration** | URLs, credentials, keys, timeouts | At startup; the application refuses to start |
| **Data** | Services, identity providers, release rules, policies | When loaded; bad data is rejected and the last good version stays active |

Each module has its own typed configuration class and sees only its own settings. Every new option must be a conscious decision: name who needs it and why code is not enough.

**Modules are wired explicitly** in one Java class. A missing or incompatible module is a compile error.

**Community:** we publish a standard application that works with configuration only. Anyone who needs another module or order builds their own application from our published modules: a small Maven project with one wiring class.

## Front channel

In order of preference: a call without user interaction, a page in the core itself, an embedded external page, a redirect.

- In the PoC, only the service and the IdP use redirects. Consent is a page in the core.
- Embedding external pages has a cost: browsers block third-party cookies in frames, and the external page must allow being embedded.
- Pages can be built in **React**, served by the core on the same origin through a small JSON API. Access, Invite and Manage also use React. Fatal errors are plain server-rendered pages. Consent then requires JavaScript, while EngineBlock has `noscript` handling.

## SAML phase-out

- Vlocky supports SAML only towards services, for the coming 5 to 10 years. SAML is never used between our own components.
 
The PoC can test this route. After an evaluation of the PoC the next steps will be decided.

## Libraries

| Purpose | Choice | Note |
|---|---|---|
| Platform | Java 21, Spring Boot 4.2, Maven | In line with other OpenConext Java applications |
| SAML towards services | [openconext-saml-java](https://github.com/OpenConext/openconext-saml-java) on OpenSAML 5 | No assertion encryption yet. OpenSAML 5 comes from the Shibboleth repository, not Maven Central. |
| OIDC | Nimbus `oauth2-oidc-sdk` | Already used in oidcng. Spring Security's OAuth2 login assumes a logged-in user in the application, which does not fit. |
| Tracing and metrics | Micrometer with OpenTelemetry | The kernel measures every module call |
| Storage | MariaDB with Flyway | Docker test container for local development |
| Architecture rules | Maven modules and ArchUnit | Breaking a rule breaks the build |

Spring stays at the edges. The domain, the pipeline and fat modules are plain Java, so unit tests need no Spring.

## Maven modules

| Module | Contents | May depend on |
|---|---|---|
| `vlocky-domain` | Domain types and ports | Nothing |
| `vlocky-kernel` | Paused logins, nonces, tracing, metrics | domain |
| `vlocky-pipeline` | The login pipeline | domain, kernel |
| `vlocky-boundary-saml`, `vlocky-boundary-oidc` | Protocols | domain, kernel |
| `vlocky-attributes`, `vlocky-policy`, `vlocky-release`, `vlocky-consent` | One module each | domain, kernel |
| `vlocky-gui` | React pages | JSON API only |
| `vlocky-app` | Wiring and configuration | Everything |

A module developer needs only `vlocky-domain`, the kernel and their own module. Each port comes with a contract test that every implementation must pass, including external ones.

## Effect on the issues

| Issue | In this design |
|---|---|
| 1 SAML endpoint, 2 OIDC relying party | The two boundary modules |
| 3 Generic API calling | Becomes a specific thin module per source. The PoC has one example. |
| 4 Redirect filter | The pause mechanism covers it. No generic redirect module, because internal redirects are a last resort. |
| 5 API to inspect state | Protected, read-only endpoint on paused logins |
| 6 Simple manipulation | Typed code, with extracting the scope as the example |
| 7 External filter in Python or TypeScript | **Conflicts** with few network calls and typed data. Possible as a thin module behind a port. Not in the PoC. See below. |
| 8 Internal UI | Consent page |
| 10 Filters and order from configuration | **Conflicts** with a static pipeline. The order moves to code, so the issue needs rewriting. |
| 11 Rich configuration class | One typed class per module instead of one shared class |

### Issue 7: filters in Python or TypeScript

**Feasible: yes. Realistic: only in a narrow form.** A script behind one typed port, such as "supply extra attributes", is realistic. A generic filter that can read and change the whole login is possible too, but it breaks the principles in this document.

| Possibility | Advantages | Disadvantages |
|---|---|---|
| **Separate service over HTTP** | Any language and library, crashes stay isolated, proven technology | Network call on each login, an extra service to deploy and version, personal data leaves the core |
| **Script inside the JVM** (GraalPy, GraalJS) | No network call, one application | Heavier runtime, slower without the Graal compiler. TypeScript must first be compiled to JavaScript. In Python, only pure Python is [production-ready](https://github.com/oracle/graalpython); native packages are experimental. |
| **Java module behind a port** | Compile-time checks, fast, one toolchain | Needs Java knowledge and a rebuild |

**Benefits**
- Quick experiments, without waiting for a core release.
- More people can contribute, including those who don't write Java.

**Risks**
- **Type safety stops at the script.** Errors appear during a login instead of at compile time. Strict validation of the result limits the damage, but does not prevent the error.
- **Security:** a script that changes attributes can change who someone appears to be. It needs the same review as core code, which removes part of the speed gain.
- **Predictability:** scripts can use time, random values or the network, so the same input may give different results.
- **Permanence:** quick experiments tend to stay in production, leaving a small team to maintain several languages.

**Advice:** keep it out of the PoC. First measure how quickly someone can build a Java module using only the port and its contract test. If that is fast enough, most of the reason for issue 7 disappears.

If there is still a need, start with HTTP behind one specific port: typed input with only the necessary data, a validated result, a strict timeout and no access to the rest of the login. The architecture already allows this, so waiting costs nothing. Consider GraalPy only if the network call proves to be a real problem. GraalPy introduces a lot of complexity upfront.

## Tabletop

A first run of the model on paper. The team should repeat it with the domain experts (note: still draft).

| Scenario | What happens | Needs |
|---|---|---|
| Normal login with consent | Two pauses, then `Completed` | Pause and resume |
| Two tabs at once | Two paused logins with their own nonces | Nothing extra |
| Two attribute sources, one slow | Queried together, merged in fixed order | Timeout per source |
| Optional source is down | Continues with "unavailable", policy decides | Difference between unavailable and absent |
| Policy denies | `Refused`, SAML error to the service | Nothing extra |
| Double click on consent | The first uses the nonce, the second is refused | Atomic use of the nonce |
| Core restarts during consent | Another instance continues | Shared storage |
| New version deployed during consent | The new version reads the old record | Version in the record |
| User abandons the login | The record expires | Cleanup job |
| Victim finishes the attacker's login | Confirmation page, and the attacker's nonce is dead | Binding cookie and new nonces |
| Consent stored, then a crash | The user logs in again and is not asked again | Storing consent twice is harmless |

**First conclusion:** no rollback, distributed transactions or general locking. Gathering steps only read, and steps that write are safe to repeat. The only concurrency control is the one-time use of a nonce.

## When to stop

If we need any of these, we are rebuilding a workflow engine or message broker. Stop and reconsider an existing product.

- Automatic retries that survive a restart
- Timers that start work by themselves
- Undoing earlier steps
- Pipelines defined in configuration
- Modules that subscribe to events

Also stop if one interface keeps growing. A port / interface that needs the whole login state is a bad smell.

## Steps

1. **Tabletop** with the domain experts: go through the scenarios, agree on names, domain types and ports.
2. **Skeleton**: domain, kernel and pipeline, with fake modules and a fake boundary. All tabletop scenarios become automated tests.
3. **Real protocols**: SAML and OIDC boundary flows.
4. **Real modules**: attributes with two concurrent sources, policy, release and consent with its page.
5. **Evaluate** with the questions below.

**Not in the first PoC:** Manage integration, IdP selection, SSO, stepup, Tiqr, OIDC towards services, logout, migration.

**If it continues:** persistent NameIDs, user IDs and consent must carry over exactly. EngineBlock's custom attribute manipulations are PHP run with `eval` and need rewriting (with for example the [SpEL](https://docs.spring.io/spring-framework/reference/core/expressions.html) framework . Its 43 Behat feature files are a ready-made checklist.

## Verification

- **Build:** fails when a module depends on another module, or when SAML or OIDC libraries appear outside a boundary.
- **Pipeline:** every tabletop scenario runs as a unit test without Spring, network or database.
- **Startup:** wrong configuration stops the application with a clear message.
- **End to end:** the [Mujina](https://github.com/OpenConext/Mujina) test service logs in through Vlocky with a test OIDC provider. Also with cookies blocked, and with a restart during consent.
- **Security:** altered, replayed and expired messages are refused, as are reused nonces.
- **Tracing:** one trace ID shows the complete login with the duration of every module.
- **Developer setup:** after cloning, one command starts a working login with fakes. No Docker.

**Evaluation questions**
- Can a new developer explain the pipeline after reading the code once?
- Can someone outside the core team build a module using only the port and its contract test?
- Did we add configuration options, and was each one worth it?
- Is this manageable for 3 to 5 developers plus external contributors?

## To decide

| Question | Proposal |
|---|---|
| Pipeline order in code, dropping issue 10 as written? | Yes |
| Missing binding cookie: confirm, refuse or ignore? | Ask the user to confirm |
| Attribute catalogue in code, so a new attribute needs a release? | Yes for the PoC, then evaluate |
| Python or TypeScript modules (issue 7)? | Not in the PoC |
