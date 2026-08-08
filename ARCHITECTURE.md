# 📐 Technical Architecture: Sidus Sovereignty

This document details the software design patterns, node trees, and script processing workflows governing the tactical battle view.

## 💾 Data Flow Architecture
The tactical real-time battle view relies on a transient Data Transfer Object (DTO) pattern. Battle packages are instantiated on the campaign map and passed dynamically into the combat arena, ensuring the 3D scene remains modular, decoupled, and sandboxed:

  GalaxyManager (Global Singleton / Strategy Layer)
            │
            ▼ Generates transient Encounter DTO
  BattleEncounterPackage (Data Transfer Object / Resource)
            │
            ▼ Passed into scene on load
  Tactical_Arena (_ready initialization loop)
            │
            ├─► Instantiates: Formation_Controllers (Team Logic)
            │         │
            │         └─► Instantiates: Fleet_Controllers (Macro Movement)
            │                   │
            │                   └─► Instantiates: Ship Hulls (Kitbash Script)
            │                             │
            │                             └─► Attaches: Modular Weapons

---

## 🌲 Scene Tree Node Standards

All instantiated combat scenes must construct and maintain the following structural hierarchy to preserve modular execution:

### 1. The Ship Hull Root
Any modular ship entity scene file follows this exact hierarchy:
* Ship_Root (CharacterBody3D or Node3D) -> Coordinates localized velocity and holds tracking data.
  * Visual_3D (Node3D) -> Container holding all visual mesh assets.
    * Hull_Mesh (MeshInstance3D) -> The physical hull blockout geometry.
    * HP_TUR_2_01 (Marker3D) -> Blender-imported Empty representing a weapon hardpoint.
      * Instantiated_Weapon_Scene (Node3D) -> Spawned dynamically on setup.

### 2. The Articulated Weapon Scene
To track targets across independent 3D planes without distorting geometry, tracking turrets must follow this exact parent-child layout:
* Weapon_Root (Node3D)
  * Turret_Base (MeshInstance3D) -> Responsible for Yaw (Horizontal tracking rotating strictly around the hardpoint's local Y-axis).
    * Turret_Barrels (MeshInstance3D) -> Responsible for Pitch (Vertical hinge elevation rotating strictly around the local X-axis relative to the base).
      * Muzzle_01 (Marker3D) -> Plain Axes Empty establishing the projectile spawn vector.

---

## ⚙️ Core Processing Systems

### 1. Time Scale Dilation (Active Pause)
All movement scripts, animation interpolation vectors, projectile velocities, and weapon reload cooldown timers must process using delta. Do not hardcode fixed intervals. This ensures operations naturally freeze or dilate alongside Engine.time_scale adjustments executed by the tactical UI layer.

### 2. Script & Math Stripping (LOD Gatekeeper)
To optimize CPU calculation overhead across massive battles:
* Individual ships evaluate camera distance via an optimized Timer looping 5 times a second.
* If a ship is beyond the defined threshold (e.g., 200 units), its attached weapon nodes run set_physics_process(false). This is only used to strip visual transform adjustments (looking_at() math). Combat simulation routines (reload timers, background damage parsing, projectile tracking) remain completely active to ensure global combat simulation consistency.
* This completely turns off the looking_at() vector calculations and resets the turret base and barrels to zero, turning the turret into a static mesh until the camera approaches.


# Sidus Sovereignty — System Architecture & Asset Standards

## 1. Core Architectural Paradigms

### 1.1 Stat-Mesh Separation Architecture
To ensure competitive balance, rapid iteration, and clean multi-faction content scaling:
* **Universal Data Resources (`data/weapons/`):** Weapon mechanics, damage profiles, tracking rates, optimal/falloff ranges, and reload timers are completely faction-agnostic. A Size 2 Railgun (`wpn_tur_rail_t2_mk1.tres`) has identical balance stats regardless of who constructs or equips it.
* **Faction-Specific Visuals (`assets/3d/factions/` & `scenes/entities/turrets/`):** Visual 3D models (`.gltf`) and articulated turret scenes (`.tscn`) are grouped by faction ID. The `TurretData` resource dynamically resolves the correct 3D model for the active ship hull's faction at runtime.
* **Fallback Primitive Rendering:** If a 3D asset is unassigned (`null`), entities automatically render lightweight Godot primitive meshes (boxes/cylinders) matching bounding dimensions (X, Y, Z) for instant logic and stress testing.

---

### 1.2 Data-Driven Custom Resource Pipeline
All game definitions inherit from GDScript `Resource` classes:

[ ResearchTechData ] --> Unlocks --> [ TurretData (.tres) ]
                                             |
                                     (Equipped onto)
                                             |
                                             v
[ HullData (.tres) ]  --> Assembled --> [ ShipDesignData (.tres) ]
                                             |
                                     (Grid Offset)
                                             |
                                             v
                                    [ FormationData (.tres) ] --> [ FleetData (.tres) ]

* **`ItemDatabase.gd` (Autoload Singleton):** Scans the `res://data/` tree on game startup, indexes all `.tres` assets into fast O(1) lookup dictionaries, and provides hardpoint socket validation logic.

---

### 1.3 Master Scene Entity Pattern
To prevent project bloat:
* **Single Master Ship Scene (`ship_base.tscn`):** A single generic scene node manages ship physics, steering, collision shape scaling, and health logic for **all** hull classes.
* **Procedural Assembly:** When spawned, `ship_base.tscn` reads its assigned `HullData` resource, instantiates the designated 3D hull mesh, parses the hardpoint socket markers, and procedurally attaches the fitted weapon scenes.

---

## 2. Repository Directory Structure (`res://`)

res://
├── assets/                          # RAW & COMPILED VISUAL / AUDIO ASSETS
│   ├── 3d/                          # 3D Mesh Files (.gltf, .blend)
│   │   ├── factions/                # Faction-Specific Visual Models
│   │   │   ├── terran/              # Terran / Human 3D Assets
│   │   │   │   ├── hulls/           # mesh_terran_cruiser_line_v1.gltf
│   │   │   │   └── weapons/         # mesh_terran_rail_t2.gltf
│   │   │   ├── silicoid/            # Silicoid / Crystalline 3D Assets
│   │   │   │   ├── hulls/
│   │   │   │   └── weapons/
│   │   │   └── mechanical/          # Mechanical / AI Network 3D Assets
│   │   │       ├── hulls/
│   │   │       └── weapons/
│   │   └── primitives/              # Primitive Meshes for Stage 1 Stress Testing
│   ├── materials/                   # Shared Shaders & PBR Materials (.tres)
│   │   ├── terran/
│   │   ├── silicoid/
│   │   └── shared/                  # Universal Shaders (Glow, Shield Bubbles)
│   └── textures/                    # Texture Maps (Albedo, Normal, ORM) per Faction
│       ├── terran/
│       ├── silicoid/
│       └── mechanical/
│
├── data/                            # GAMEPLAY DATA RESOURCES (.tres) & TABLES
│   ├── weapons/                     # Universal Weapon Stats (Faction-Agnostic)
│   │   ├── wpn_tur_pd_t1_mk1.tres   # Size 1 Point Defense Autocannon
│   │   ├── wpn_tur_rail_t2_mk1.tres # Size 2 Dual Railgun
│   │   └── wpn_bay_vls_t2_swarm.tres# Size 2 VLS Missile Swarm
│   ├── hulls/                       # Faction-Specific Hull Data (Hardpoint Layouts)
│   │   ├── terran/                  # hull_terran_cruiser_v1.tres
│   │   ├── silicoid/                # hull_silicoid_cruiser_v1.tres
│   │   └── mechanical/              # hull_mech_cruiser_v1.tres
│   ├── factions/                    # FactionData (.tres) Definitions
│   ├── tech/                        # Research Tree Nodes (.tres)
│   └── tables/                      # Master Balance Spreadsheet CSVS (weapons_balance.csv)
│
├── scenes/                          # GODOT SCENE FILES (.tscn)
│   ├── entities/                    # Active Runtime Entities
│   │   ├── ships/                   # ship_base.tscn (Master Ship Entity)
│   │   └── turrets/                 # Articulated Dual-Axis Turrets
│   │       ├── terran/              # turret_terran_rail_t2.tscn
│   │       ├── silicoid/            # turret_silicoid_rail_t2.tscn
│   │       └── primitive/           # turret_primitive_t2.tscn
│   ├── ui/                          # UI Windows & Viewports
│   │   ├── ship_designer.tscn       # 3D Ship Designer & Fitting Viewport
│   │   └── fleet_designer.tscn      # Fleet Project Assembly UI
│   └── tactical/                    # tactical_arena.tscn (3D Battle Space at Y=0)
│
├── scripts/                         # GDSCRIPT CODEBASE (.gd)
│   ├── autoload/                    # ItemDatabase.gd, EventBus.gd
│   ├── data/                        # Resource Definitions (HullData.gd, TurretData.gd)
│   ├── tactical/                    # Movement, Steering, EVE Tracking Math, MultiMesh
│   └── ui/                          # ShipDesignerController.gd
│
└── user/                            # RUNTIME USER SAVES
    └── designs/                     # Custom Ship Blueprint Resources (.tres)

---

## 3. Semantic Naming Conventions

### 3.1 Custom Resource Files (`.tres`)
* **Universal Weapons:** `wpn_[mount]_[family]_t[tier]_[variant].tres`
  * Example: `wpn_tur_rail_t2_mk1.tres` (Size 2 Dual Railgun Mk I)
  * Example: `wpn_bay_vls_t2_swarm.tres` (Size 2 Swarm Missile VLS)
* **Faction Hulls:** `hull_[faction]_[class]_[variant].tres`
  * Example: `hull_terran_cruiser_line_v1.tres`
  * Example: `hull_silicoid_cruiser_hive_v1.tres`
* **Research Tech Nodes:** `tech_[branch]_[family]_t[tier].tres`
  * Example: `tech_bal_railguns_t2.tres`

### 3.2 Hardpoint Sockets (Blender Plain Axes Empties & Marker3D)
Hardpoint sockets embedded on 3D hull meshes follow the strict format:

`HP_[TYPE]_[SIZE]_[ID]`

* **`[TYPE]`:** `TUR` (Articulated Turret), `SPN` (Fixed Spinal), `BAY` (Internal Silo/Hangar), `UTIL` (Utility).
* **`[SIZE]`:** `1` (Size 1 / 5m footprint), `2` (Size 2 / 10m footprint), `4` (Size 4 / 20m footprint).
* **`[ID]`:** 2-digit index (`01`, `02`, `03`...).
* *Example:* `HP_TUR_2_01` (Size 2 Surface Turret Socket #1).

---

## 4. Coordinate & Physics Standards

1. **Metric Scale Baseline:** `1.0 Unit = 1.0 Meter` across all modeling software (Blender/FreeCAD) and the Godot 4 engine.
2. **Hull Coordinate Alignment:**
   * **Forward Facing:** Ships strictly face down the **Negative Y-Axis (`-Y`)**.
   * **Upward Elevation:** Vertical height extends along **Positive Z-Axis (`+Z`) in Blender**, mapping to **Positive Y-Axis (`+Y`) in Godot 4**.
   * **Origin:** Absolute origin `(0, 0, 0)` is centered laterally along `X = 0, Y = 0`, with the belly/waterline resting flush at `Z = 0`.
3. **Tactical Plane Clamping (`Y = 0.0`):** All operational fleet pathfinding, movement, vector steering, and spatial target queries take place clamped to the horizontal `Y = 0.0` tactical plane. Visual-only child containers execute subtle vertical floating/banking transforms.
