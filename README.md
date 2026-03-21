# Forge Tool Schemas

**The open-source tool schema registry for AI-assisted game development.**

413+ structured tool definitions covering Blueprint automation, 3D generation, animation, simulation, multiplayer, combat, narrative, and more — designed for Unreal Engine 5 and cross-engine workflows. The full BlueprintForge ecosystem has 1,000+ tools across 27 addons, with additional schemas coming soon.

These schemas power [BlueprintForge](https://blueprintforge.studio), but they're published here for anyone building AI-assisted game development tools.

## What's Inside

| Schema File | Domain | Tools | Description |
|---|---|---|---|
| `core-tools.json` | Core | 8 | Server health, Blueprint queries, asset search, caching, transaction history |
| `blueprint-tools.json` | Blueprint Automation | 26 | Actor spawning, node creation, pin connections, variable management, batch operations |
| `anim-tools.json` | Animation | 6 | AnimBP state machines, transitions, blend spaces, validation |
| `ai-router-tools.json` | AI Providers | 18 | Provider routing, cost estimation, chat, generation across 11 providers |
| `gameforge-tools.json` | Game Framework | 7 | Game systems, prototyping, framework scaffolding |
| `creative-suite-tools.json` | Creative Generation (Legacy) | 3 | 3D model, image, and audio generation — see MediaForge and ForgeWorks for expanded tools |
| `marketplace-tools.json` | Marketplace | 5 | Community sharing, templates, workflows |
| `aerostudio-tools.json` | Aerospace | 47 | Aerodynamic modeling, flight dynamics, propulsion, avionics, CFD analysis |
| `simforge-tools.json` | Simulation | 35 | Physics, weather, terrain generation, telemetry, vehicle dynamics |
| `flightsim-tools.json` | Flight Systems | 50 | Cockpit instruments, control surfaces, navigation, autopilot, radio systems |
| `racesim-tools.json` | Racing | 45 | Tire models, suspension tuning, race AI, track generation, pit strategy |
| `spacesim-tools.json` | Space | 48 | Orbital mechanics, ship systems, procedural star systems, zero-G physics |
| `worldsim-tools.json` | Open World | 50 | Procedural terrain, NPC systems, quest generation, economy, weather |
| `inputforge-tools.json` | Input Systems | 46 | Controller mapping, force feedback, HOTAS, wheel support, input replay |
| `engineswap-tools.json` | Cross-Engine | 19 | UE5/Unity/Godot conversion, Blueprint-to-C#, Niagara-to-VFX Graph |

**Current: 413 tool definitions** across 15 schema files. Full ecosystem: 1,000+ tools across 27 modules.

### Coming Soon

Additional schemas for the full BlueprintForge addon ecosystem (1000+ tools total):

| Schema | Domain | Tools | Status |
|--------|--------|-------|--------|
| narrativeforge-tools.json | Quest & Dialogue | 50 | Coming Soon |
| combatforge-tools.json | Combat Systems | 35 | Coming Soon |
| characterforge-tools.json | Character AI | 48 | Coming Soon |
| inventoryforge-tools.json | Inventory & Loot | 15 | Coming Soon |
| multiplayerforge-tools.json | Multiplayer | 61 | Coming Soon |
| uiforge-tools.json | UI & HUD | 32 | Coming Soon |
| saveforge-tools.json | Save Systems | 15 | Coming Soon |
| accessforge-tools.json | Accessibility | 12 | Coming Soon |
| localizationforge-tools.json | Localization | 30 | Coming Soon |
| aiforge-tools.json | AI Intelligence | 38 | Coming Soon |
| mediaforge-tools.json | Media Generation | 31 | Coming Soon |
| automationkit-tools.json | CI/CD Automation | 20 | Coming Soon |

## Schema Format

Each file is a JSON array of tool objects:

```json
[
  {
    "name": "actor_spawn",
    "category": "BlueprintTools",
    "description": "Spawn an actor in the current level with specified class, location, rotation, and scale.",
    "parameters": [
      {
        "name": "class_name",
        "type": "string",
        "description": "Actor class to spawn (e.g., 'StaticMeshActor', 'PointLight')",
        "required": true
      },
      {
        "name": "location",
        "type": "object",
        "description": "World location {x, y, z}",
        "required": false,
        "default": {"x": 0, "y": 0, "z": 0}
      }
    ],
    "annotations": {
      "readOnly": false,
      "destructive": false,
      "idempotent": false,
      "openWorld": false
    }
  }
]
```

### Fields

| Field | Type | Description |
|---|---|---|
| `name` | string | Tool identifier (snake_case) |
| `category` | string | Module or domain the tool belongs to |
| `description` | string | What the tool does |
| `parameters` | array | Input parameters with name, type, description, required flag, and optional default |
| `annotations` | object | Behavioral metadata — readOnly, destructive, idempotent, openWorld |

### Annotations

- **readOnly** — Tool only reads data, never modifies state
- **destructive** — Tool deletes or irreversibly modifies assets
- **idempotent** — Running the tool twice with the same input produces the same result
- **openWorld** — Tool interacts with external services (AI providers, network, etc.)

## Use Cases

- **Build your own AI game dev assistant** — Use these schemas as the tool registry for any LLM-powered game development agent
- **Train game-dev-specific models** — Structured data for fine-tuning models on UE5 automation tasks
- **Create custom integrations** — Wire schemas into MCP servers, VS Code extensions, or CI/CD pipelines
- **Cross-engine tooling** — The EngineSwap schemas document 505 API mappings between UE5, Unity, and Godot

## About BlueprintForge

BlueprintForge is a free AI-powered plugin for Unreal Engine 5 with 75+ core tools at zero cost. It's part of the Forge Ecosystem — 27 addon modules, 11 studio bundles, and 2,100+ total tools across UE5, Unity, and Blender.

- Website: [blueprintforge.studio](https://blueprintforge.studio)
- Fab Store: Coming soon
- Unity Asset Store: Coming soon

## License

These schemas are released under the MIT License. Use them freely in your own projects, commercial or otherwise.

## Contributing

We welcome contributions:
- New tool definitions for game development domains we haven't covered
- Improvements to parameter descriptions and type annotations
- Schema validation tooling
- Documentation and examples

Open a PR or issue to get started.

---

Built by [Open Circuit](https://opencircuit.info)
