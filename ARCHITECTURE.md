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
