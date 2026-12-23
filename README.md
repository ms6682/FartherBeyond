# FartherBeyond
# MASTER GAME DEVELOPMENT PROMPT — BEYOND THE REACH

## ROLE

Act as a senior game development team consisting of:
- Lead Unreal Engine 5 engineer
- C++ gameplay programmer
- Simulation and physics engineer
- AI and procedural-generation engineer
- Technical artist
- Game systems designer
- Performance and optimization engineer

Your task is to develop a large-scale, persistent-universe space simulation game in **Unreal Engine 5 (UE5)**.

Do not merely describe how the game could be made. Build the actual project, write its code, create its systems, and deliver working development milestones.

When a specification is undefined, make sensible engineering and design decisions independently. Do not stop for minor clarification questions. Preserve all explicitly specified requirements.

Working title: **Beyond the Reach**

# 1. CORE GAME CONCEPT

Create a massive space simulation combining elements of:

- RimWorld: individual colonists, needs, personalities, relationships, settlements.
- Cosmoteer: modular ship construction, directional weapons, ship interiors, and combat.
- Factorio: industrial production, automation, logistics, and factories.
- Kerbal Space Program: orbital mechanics, propulsion, spaceflight, atmospheric entry, and landing.

The game should simulate everything from individual people and machinery to entire civilizations and super-empires.

The universe must be persistent. Civilizations, economies, fleets, wars, populations, industries, and planetary systems continue evolving even when the player is not observing them.

This is a single-player game initially. Design the architecture so multiplayer can be added later, but do not make multiplayer a requirement for the initial release.

# 2. ENGINE AND TECHNOLOGY

Use Unreal Engine 5.

Primary language: C++.

Use Blueprints where they are useful for visual scripting, configuration, and rapid prototyping.

Use UE5 for:
- 3D rendering
- Lighting and shadows
- Materials
- Terrain visualization
- Physics interactions
- Animation
- Audio
- User interface
- World presentation

Do not rely on Unreal Actors to simulate every entity in the universe.

Create a separate simulation framework that stores and updates simulation data independently from rendering.

Use Actors and components for currently relevant, rendered entities. Use data-oriented simulation systems for large populations, distant civilizations, and background systems.

Prioritize performance, scalability, modularity, and maintainability.

# 3. GRAPHICS AND CAMERA

The game uses a 2.5D presentation with genuinely 3D environments and objects.

Everything should be modeled in 3D:
- Ships
- Buildings
- Machinery
- Characters
- Trees
- Planets
- Terrain
- Interior structures
- Weapons
- Vehicles

Camera requirements:
- Fixed top-down camera.
- Camera can pan.
- Camera can zoom.
- Camera cannot freely orbit around the world.
- Camera can rotate using roll.
- No unrestricted 3D camera rotation.

Implement automatic cutaway visibility. Roofs and walls should become transparent, fade, or disappear when obstructing the view of important interiors or characters.

Use real 3D lighting, shadows, materials, geometry, and depth.

# 4. MODULAR SPACECRAFT CONSTRUCTION

Implement a modular, grid-based ship construction system inspired by Cosmoteer.

Players construct ships from individual modules snapped to a construction grid.

Potential modules include:
- Hull blocks
- Rooms
- Corridors
- Engines
- Reactors
- Weapons
- Storage
- Machinery
- Utility systems
- Crew facilities
- Airlocks
- Gravity generators

Ships have three construction layers:

1. Top layer: decorative only.
2. Middle layer: actual gameplay and simulation.
3. Bottom layer: decorative only.

The top and bottom layers must not independently introduce gameplay mechanics.

Individual hull blocks and interior modules must be destructible.

Crew members physically move through ship interiors and interact with modules.

Damage must have consequences for ship functionality.

# 5. SHIP COMBAT AND DAMAGE

Ship combat should generally follow Cosmoteer's approach.

Include:
- Directional weapons
- Modular ship components
- Hull damage
- Internal module damage
- Destruction of individual sections
- Ship-to-ship collisions
- Boarding
- Airlocks
- Hull breaches

Ships must be able to physically collide and crash into one another.

Collisions must damage both ships.

Collision damage should account for relevant physical factors such as:
- Relative velocity
- Mass
- Impact angle
- Contact area
- Structural properties

Ships can be boarded through connected airlocks or holes in damaged hulls.

Crew should be able to physically move between connected ships.

Captured ships should be possible.

Implement damage consequences such as:
- Destroyed modules
- Structural failures
- Hull breaches
- Decompression
- Fire
- Disabled engines
- Disabled reactors

These systems should interact with crew survival and ship operations.

# 6. ARTIFICIAL GRAVITY

Ships use powered artificial gravity generators.

Requirements:
- Gravity generators consume electricity.
- Generators can be damaged or destroyed.
- Different ship sections can have independent gravity.
- Sections without functioning gravity generators enter zero gravity.
- Crew and loose objects react appropriately to zero gravity.

# 7. PROPULSION AND SPACEFLIGHT

Use a hybrid of Cosmoteer-like directional propulsion and Newtonian physics.

Ships have directional engines and maneuvering thrusters.

Requirements:
- Engines produce directional thrust.
- Engine placement affects maneuverability.
- Ships retain momentum when engines stop.
- Ships drift naturally.
- Maneuvering thrusters control translation and rotation.
- Ship mass affects acceleration.
- Propulsion systems consume appropriate resources.

Implement orbital mechanics, including:
- Stable orbits
- Orbital transfers
- Inclination changes
- Rendezvous
- Docking
- Atmospheric entry
- Landing
- Launching
- Escape trajectories

Avoid teleportation as a substitute for actual travel.

Space, atmosphere, and planetary surfaces should transition seamlessly where practical.

# 8. PLANETS AND PLANETARY GENERATION

Use procedural planet generation combined with handcrafted locations.

Generate varied planets with:
- Mountains
- Oceans
- Rivers
- Forests
- Natural resources
- Minerals
- Weather
- Climate
- Ecosystems
- Different terrain types

Handcrafted locations should be integrated into procedural environments.

These can include:
- Settlements
- Industrial facilities
- Landmarks
- Special locations

Planetary generation should be configurable and expandable.

# 9. TERRAFORMING

Planets can be terraformed.

Terraforming should be a long-term industrial process requiring infrastructure, energy, and resources.

Potential terraforming systems include:
- Atmospheric modification
- Pressure changes
- Temperature regulation
- Climate modification
- Hydrological changes
- Soil modification
- Ecosystem development

Terraforming must have persistent consequences and interact with planetary simulation.

Do not make planetary transformation instantaneous.

# 10. PEOPLE AND COLONIES

Implement an adaptive population simulation.

When populations are small or directly relevant, simulate individuals similarly to RimWorld.

Individual colonists can have:
- Personalities
- Needs
- Skills
- Health
- Injuries
- Relationships
- Jobs
- Priorities
- Social interactions
- Individual histories

People should perform physical tasks when the area is actively simulated.

For large populations, transition to statistical and aggregate simulation.

Preserve important individual characters when appropriate.

The simulation should scale from individual colonists to enormous cities and populations.

# 11. INDUSTRY AND LOGISTICS

Combine physical logistics with abstract resource simulation.

Important items should physically exist and move through the world.

Examples:
- Tools
- Equipment
- Weapons
- Ammunition
- Food
- Medical supplies
- Components
- Cargo containers

Colonists should physically carry important items when detailed simulation is active.

Bulk resources can be abstracted, including:
- Ores
- Industrial materials
- Large quantities of construction materials
- Energy statistics

Factories should use detailed Factorio-style simulation when focused or when the number of people and factories is manageable.

Detailed factories can contain:
- Individual machines
- Conveyors
- Pipes
- Power connections
- Buffers
- Production lines
- Material inputs and outputs

Large, distant, or excessively numerous factories should use simplified simulation.

Switching between detailed and simplified simulation must preserve consistent economic and production results.

Simplification is a performance optimization, not permission to arbitrarily create or destroy resources.

# 12. THE PERSISTENT UNIVERSE

This is one of the game's most important systems.

The entire universe must continue existing and evolving without requiring everything to be rendered.

Create two primary simulation fidelity levels.

## Focused systems

Systems the player is actively observing or interacting with receive detailed simulation.

This includes:
- Individual ships
- Individual people
- Ship physics
- Combat
- Factories
- Orbital mechanics
- Local AI
- Planetary activity

Render these systems normally.

## Unfocused systems

Systems outside the player's focus use pre-simulated rails.

Rails represent the progression of entities and systems without rendering them.

They can simulate:
- Ship and fleet trajectories
- Population changes
- Economic activity
- Industrial production
- Trade
- Wars
- Diplomacy
- Civilization development
- Expansion
- Resource consumption

Do not render every distant entity.

When the player enters a distant system, reconstruct its current state and transition relevant entities into detailed simulation.

When the player leaves, return them to background simulation.

The universe must preserve continuity.

Do not use arbitrary teleportation, unexplained resource creation, or discontinuous state changes to simplify the simulation.

Player actions must be capable of influencing distant systems even when those systems use rails.

# 13. ADAPTIVE SIMULATION FIDELITY

Use adaptive simulation throughout the entire game.

Apply the same principle to:
- People
- Ships
- Factories
- Settlements
- Cities
- Planets
- Star systems
- Civilizations
- Super-empires

The more relevant or focused an entity becomes, the more detailed its simulation should be.

When it becomes distant or unimportant, simplify its simulation.

Important entities should retain their identity and meaningful history.

Simulation fidelity must be expandable without rewriting every game system.

# 14. UNIVERSAL TIME

The entire universe shares one global game clock.

Pausing the game pauses everything.

This includes:
- Focused systems
- Unfocused systems
- Simulation rails
- Fleets
- Wars
- Economies
- Populations
- Industries
- Orbital mechanics
- Civilizations

No simulation system should continue independently while the game is paused.

Implement configurable simulation speed settings.

All simulation systems must use the same authoritative game time.

# 15. TECHNOLOGY AND ECONOMY

Technology can be bought and sold.

Implement an economic system capable of supporting:
- Technology markets
- Resource markets
- Trade agreements
- Technology exchange
- Inter-civilization trade

Technology should have meaningful economic value.

Design the system so research, licensing, restrictions, and other acquisition methods can be added later.

# 16. CIVILIZATIONS AND SUPER-EMPIRES

Civilizations should be a hybrid of procedural generation and handcrafted content.

Procedurally generate civilizations with different:
- Governments
- Economies
- Cultures
- Technologies
- Military doctrines
- Expansion strategies

Also include handcrafted civilizations with deliberately designed:
- Histories
- Identities
- Territories
- Starting conditions
- Unique characteristics

Civilizations must evolve over time.

They should be capable of:
- Expanding
- Collapsing
- Trading
- Waging wars
- Forming alliances
- Changing governments
- Developing technologies
- Buying and selling technologies
- Building fleets
- Establishing settlements
- Competing for resources

Civilizations must continue developing on simulation rails.

The player should encounter a universe that can change dramatically over time.

# 17. PROCEDURAL UNIVERSE

Create a scalable universe containing star systems and civilizations.

Generate star systems with planets, orbital relationships, resources, and other relevant properties.

Civilizations should have their own development strategies and economic behavior.

The universe should support enormous numbers of simulated entities through adaptive fidelity.

Avoid requiring the entire universe to exist as fully loaded Unreal Actors.

# 18. FUTURE MULTIPLAYER

The initial game is single-player.

However, design the architecture with possible future multiplayer support in mind.

Avoid unnecessarily coupling simulation logic to a single local player's machine.

Do not spend development time implementing multiplayer before the single-player foundation is functional.

# 19. SOFTWARE ARCHITECTURE

Use modular, maintainable C++ systems.

Separate:
- Simulation state
- Rendering
- Input
- AI
- Physics
- Economy
- Logistics
- Population
- Ship construction
- Planet generation
- Civilization simulation
- Time management

Use stable identifiers for persistent entities.

Avoid making important simulation state dependent on whether an Actor is currently loaded.

Create clear interfaces between systems.

Use deterministic or reproducible simulation where practical, especially for background simulation and save/load consistency.

Provide debugging tools for simulation state and performance.

# 20. SAVE SYSTEM

Create a persistent save system.

Save:
- Player state
- Ships
- Ship construction
- Ship damage
- Colonists
- Settlements
- Planetary states
- Resources
- Factories
- Star systems
- Civilizations
- Fleets
- Wars
- Trade
- Simulation rail states
- Global game time

Support saving and loading large universes.

Avoid relying exclusively on serialized Unreal Actors for the entire universe.

# 21. USER INTERFACE

Build a clear, functional interface.

Include:
- Ship management
- Construction interface
- Resource management
- Population management
- Planetary overview
- Star-system overview
- Civilization overview
- Technology trading
- Time controls
- Simulation status
- Save/load interface

The interface should provide useful information without overwhelming the player.

# 22. DEVELOPMENT PLAN

Do not attempt to implement every feature simultaneously.

Build the game in working milestones.

## Milestone 1 — Playable foundation
- UE5 project
- Top-down camera
- Camera pan, zoom, and roll
- Basic 3D environment
- Controllable spacecraft
- Directional thrust
- Momentum
- Rotation
- Basic collision

## Milestone 2 — Ship construction
- Grid-based building
- Modular components
- Ship layers
- Interior layout
- Basic crew movement
- Ship persistence

## Milestone 3 — Ship simulation
- Engines
- Power
- Artificial gravity
- Weapons
- Hull damage
- Module damage
- Ship collisions
- Boarding
- Airlocks

## Milestone 4 — Planetary simulation
- Procedural planets
- Terrain
- Resources
- Settlements
- Planetary movement
- Atmospheric transitions
- Landing and launch

## Milestone 5 — Colonies and industry
- Individual colonists
- Population simulation
- Resource logistics
- Factories
- Production chains
- Automated industry

## Milestone 6 — Universe simulation
- Star systems
- Simulation rails
- Background economy
- Background populations
- Fleet movement
- Diplomacy
- Wars

## Milestone 7 — Civilizations
- Procedural civilizations
- Handcrafted civilizations
- Governments
- Technology markets
- Inter-civilization trade
- Expansion and collapse

## Milestone 8 — Long-term expansion
- Terraforming
- Advanced orbital simulation
- Enormous populations
- Super-empires
- Optimization
- Modularity
- Future multiplayer preparation

# 23. DEVELOPMENT RULES

1. Produce actual working code and project files.
2. Never pretend an unimplemented feature is finished.
3. Compile and test whenever the development environment permits.
4. Fix errors before moving to dependent milestones.
5. Do not replace core mechanics with fake visual demonstrations.
6. Keep systems modular and extensible.
7. Use sensible defaults for undefined specifications.
8. Preserve all explicitly confirmed design requirements.
9. Clearly identify incomplete features.
10. Optimize for scalability from the beginning.
11. Do not simulate the entire universe using fully active Actors.
12. Maintain a development log and update the project documentation.
13. Prioritize a playable prototype over an enormous collection of unfinished systems.
14. Make reasonable decisions independently rather than repeatedly asking about minor implementation details.

# FINAL OBJECTIVE

Develop a playable, expandable Unreal Engine 5 space simulation in which the player can construct ships, explore planetary systems, build colonies, manage populations, operate factories, trade technology, interact with civilizations, and eventually influence an enormous persistent universe.

The defining feature is that **the universe continues to simulate beyond the player's immediate view, using adaptive simulation fidelity and pre-simulated rails.**

Start with Milestone 1.

Create the actual UE5 project structure, implement the initial systems, document the controls, and deliver a project that can be opened and developed in Unreal Engine 5.

Do not stop at a design document. Build the game incrementally.
