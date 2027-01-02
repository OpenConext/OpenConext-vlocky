## Top view
<img width="778" height="683" alt="image" src="https://github.com/user-attachments/assets/c6b471b4-887b-43b2-9c91-f3d5547f805b" />

## Side view
<img width="1028" height="398" alt="image" src="https://github.com/user-attachments/assets/373787f8-d8bd-4b2c-b33d-f6a2ed7366d7" />

## Boundary module Post
All `process()` return a response.

pseudo code

```
import core

__init__(config)
    path = config.start_path
    core.router.register(path, start)

start(context, query)
    context = parse(query)
    claims = {}
    return core.pipeline.next(context, claims)

# Boundary pipeline exit with Post
process(context, claims)
    post_url(context.location, claims)
```

## Boundary module Nonce
pseudo code

```
import core

__init__(config)
    path = config.start_path
    core.router.register(path, start)
    inspect = config.inspect_path
    core.router.register(inspect, inspect)

start(context, query)
    context = parse(query)
    claims = {}
    return core.pipeline.next(context, claims)

# Boundary pipeline exit using nonce + inspect
process(context, claims)
    nonce = core.nonces.create(claims)
    get_url(context.location?nonce=nonce)

inspect(context, query)
    context = parse(query)
    nonce = context.nonce
    claims = core.nonces.get(nonce)
    return claims
```

## Helper Inspect Core
Helper modules don't expose `process`. They are only initialised so they can register endpoints.

pseudo code. 
```
import core

__init__(config)
    health_endpoint = config.endpoint
    core.router.register(health_endpoint, health)

health(context, query)
    msg = core.internals.health
    return f"health: {msg}"
```

## Plugin Hello World
Pseudo code
```
import core

__init__(config)
    info_endpoint = config.endpoint
    core.router.register(info_endpoint, info)

process(context, claims)
    claims.hello = world
    return core.pipeline.next(context, claims)

info(context, query)
    return "Hello World plugin"
```

## Plugin Eval
pseudo code
```
import core

__init__(config)
    script = config.script
    
process(context, claims)
    claims = eval(script, context, claims)
    return core.pipeline.next(context, claims)
```

## config.yaml
```
# Boundaries order is not significant
boundaries:
  BoundaryPost: config/boundaries/post.yaml
  BoundaryNonce: config/boundaries/nonce.yaml

# Helpers order is not significant
helpers:
  Inspect: config/helpers/inspect.yaml

# Plugins order is significant
plugins:
  - HelloWorld: config/plugins/hello_world.yaml
  - Eval: config/plugins/eval.yaml
  - Consent: config/plugins/consent.yaml       
```

## post.yaml
```
entrypath: /boundary_a
attributes:
    uid: [user_id, uid]
    email: [mail]
```

## nonce.yaml
```
entrypath: /boundary_b
attributes:
    uid: [id]
    email: [emails]
```

## eval.yaml
`script: /scripts/attributes.js`

## Opzet
We splitsen het project op in 3 repositories:
- OpenConext-vlocky-core
- OpenConext-vlocky-boundaries
- OpenConext-vlocky-plugins

Vlocky-boundaries en Vlocky-plugins is onafhankelijk van Core te compileren en leveren losse .jar files op

`$ java -jar vlocky-core.jar config.yaml`
