# AI Xianxia Open World

A UE5 open-world xianxia (cultivation) game prototype built with an AI-assisted production pipeline.

## Vision
A high-freedom cultivation world on a single detailed continent: join a sect or wander as a rogue cultivator, chase opportunities, build a reputation, make enemies and allies, and grow through cultivation realms. The world should react to the player instead of following a fixed script.

## Core systems in design / prototyping
- Open-world continent as the first playable region, with the wider world reserved for later expansion
- Two switchable visual styles sharing terrain, animation, story and saves: realistic 3A-style and high-detail 3D semi-realistic guoman
- Destructible objects gated by cultivation realm, with fragments that can be collected, fused and repaired
- NPCs with identities, factions, memory of grudges and gratitude, driven by behaviour trees for crowds and small AI models for named characters
- Sects, rogue cultivation, wanted/reputation and cause-and-effect systems

## AI asset pipeline
- Image-to-3D generation (TRELLIS.2 and similar models) for characters, props, pills, creatures, mountains and the continent itself
- Super-resolution input preparation and high-detail mesh generation for hero assets
- Procedural / code modelling for buildings and structured objects
- Asset review loop: generate, inspect, regenerate at higher detail, then prepare for UE5 materials and lighting

## Status
Early prototype and asset production. Dozens of game assets (pills, props and character models) have already been generated through the pipeline; game systems are being designed and prototyped in UE5.

## Planned use of Grok
- Grok Build / coding agents for UE5 gameplay systems and pipeline tooling
- Grok API for named-NPC dialogue, memory and decision making
- Imagine for concept art and image-to-3D source images
- Grok Bot for production automation and asset-review workflows
