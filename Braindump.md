## Top view
<img width="778" height="683" alt="image" src="https://github.com/user-attachments/assets/c6b471b4-887b-43b2-9c91-f3d5547f805b" />

## Side view
<img width="1028" height="398" alt="image" src="https://github.com/user-attachments/assets/373787f8-d8bd-4b2c-b33d-f6a2ed7366d7" />

## Boundary module
pseudo code

```
import core

__init__(config)
    path = config.entrypath
    core.router.register(path, start)

start(context, query)
    context = parse(query)
    claims = {}
    core.pipeline.next(context, claims)

finish(context, claims)
    post_url(context.location, claims)
```


## Plugin Hello World
Pseudo code
```
import core

__init__(config)
    core.router.register('/info', info)

process(context, claims)
    claims.hello = world
    core.pipeline.next(context, claims)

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
    core.pipeline.next(context, claims)
```

## config.yaml
```
boundaries:
  BoundaryPost: config/boundaries/post.yaml
  BoundaryNonce: config/boundaries/nonce.yaml

plugins:
  - HelloWorld: config/plugins/hello_world.yaml
  - Eval: config/plugins/eval.yaml
  - Consent: config/plugins/consent.yaml
```

## post.yaml
`entrypath: /boundary_a`

## nonce.yaml
`entrypath: /boundary_b`

## eval.yaml
`script: /scripts/attributes.js`

## Opzet
We splitsen het project op in 3 repositories:
- OpenConext-vlocky-core
- OpenConext-vlocky-boundaries
- OpenConext-vlocky-plugins

Vlocky-boundaries en Vlocky-plugins is onafhankelijk van Core te compileren en leveren losse .jar files op

`$ java -jar vlocky-core.jar config.yaml`
