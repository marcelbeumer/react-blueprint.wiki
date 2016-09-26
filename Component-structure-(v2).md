Loosely following InterNations model:
Loosely following InterNations model:

- base: 100% flat base components, mostly presentational, should contain all UI building blocks for entire app!
  - can not compose, use visualizers or copy paste if base components share things
- composed: composition of base and connected components, typically parts of the screen
  - may use connectors and enhancers on the fly
  - should shy away from custom connectors and enhancers
  - if truly needed: can have own connector/connected/enhancer subfolders:
    - composed/Component/index.js
    - composed/Component/connected/*
    - ...
- connected: connected version of a base or composed component
  - connects single component, can not compose
  - always try to connect as low as possible, it's rarely desirable to connect composed components
- connector: configurable connect factory
- enhancer: HOC factories (clickable, listOf)
- visualizer: in case base components "share" certain markup / style they can use visualizers. Example: two base components use same button style as part of their markup/UI
