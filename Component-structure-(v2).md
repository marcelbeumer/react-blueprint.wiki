
- base: 100% flat base components
- composed: composition of base and connected components
- connected: connected version of a single(!) base or composed component
- connector: configurable connect factory
- enhancer: HOC factories

Guidelines:

- keep all components as flat and re-usable as possible
- always connect as low as possible; it's rarely desirable to connect a composed component
- composed components are may use connectors but may not connect in component code
- if there is really no other way, composed components may have their own connected and connector folders:
  - composed/Component/index.js
  - composed/Component/connected/*
  - composed/Component/connector/*