# 🌌 Sidus Sovereignty

A performance-focused, real-time tactical space grand strategy game built in **Godot 4** utilizing **GDScript** and **Blender** modular asset pipelines. 

## 🚀 Core Engine Pillars & Design Constraints

To achieve smooth tactical simulation with large fleets, the engine adheres to two strict structural design principles:

1. **The 2D-in-3D Constraint (Y=0):** All physical combat entities (Ship Hulls, Fleets, Projectiles) are rendered in full 3D space but are physics-constrained strictly to a flat horizontal plane where the Y-coordinate parameter equals 0.0. 
2. **Three-Tier Spatial Hierarchy:** The scene tree does not manage flat lists of objects. Entities are strictly structured as:
   Tactical_Arena ➔ Formation_Controller ➔ Fleet_Controller ➔ Ship_Hulls

---

## 🛠️ Global Asset Pipeline Standards

### 📡 Hardpoint Naming Conventions
Hardpoints are created in Blender using Plain Axes Empties (imported into Godot as Marker3D nodes). Because spatial transformation matrices are automatically derived from the node's local coordinates, the naming syntax strictly encodes only Type and Grid Size:

`HP_[Type]_[Size]_[Index]`

#### 1. Type & Firing Arc Classifications ([Type])
* SPN — Spinal Mount: Fixed 0° forward-facing prow slot; zero rotation. Fires strictly along the hull's nose vector.
* TUR — Turret Mount: Omnidirectional tracking mount; rotates dynamically around its local Z-axis.
* BRD — Broadside Mount: Flank-restricted firing arc array; fixed outward from the hull sides.
* BAY — Hangar Bay: Carrier deployment launch tubes and staging docks.
* SYS — Systems/Utility: Internal/surface nodes for sensors, reactors, and shields.

#### 2. Grid Sizing & Nesting Rules ([Size])
The numeric sizing acts as a modular grid nesting system:
* 1 — Single Slot (1x1): Light components, point defense systems, basic sensors.
* 2 — Double Slot (2x1): Medium destroyer weaponry, twin-mount modules.
* 4 — Quad Square Slot (2x2): Capital artillery nodes. *Modular Nesting Rule:* A Size 4 slot can alternatively host one size 4 module, two Size 2 modules, or four independent Size 1 modules. hardpoint nesting is calculated procedurally at runtime via local coordinate mathematical tracking arrays using a standardized base alignment grid unit $U$.

---

## 🗂️ Day 1 Backlog & Production Roadmap

### Loop 1: Core Framework & Initialization
* [ ] Ticket 1.1 - 1.4: Data Layer Resources (FormationData, FleetData, ShipData) and Singletons.
* [ ] Ticket 1.5: 3D Environment initialization with Y=0 visual grid tracking.
* [ ] Ticket 2: WARNO-style Tactical UI frame with Active Pause Time dilation controls.

### Loop 2: Modular Assembly & Entity Spawning
* [ ] Ticket 3.1: [Art] Faction Alpha Prototype Hull Blockout (Angular design language, 100m x 25m x 15m, Nose to -Y).
* [ ] Ticket 3.2: [Art] Articulated Size 2 Cannon Turret Asset (Turret_Base Yaw / Turret_Barrels Pitch).
* [ ] Ticket 3.3: [Programming] Automated Weapon Assembly Logic (Dynamic string parser & snap loop).
* [ ] Ticket 3.4: [Programming] Two-Step Performance LOD & Animation/Script Stripping.

### Loop 3: Tactical Execution & Combat
* [ ] Ticket 4.1: [Programming] Tactical Scene Entity Spawning & Multi-Tier Hierarchy Setup.
* [ ] Ticket 4.2: [Programming] Fleet-Level Vector Steering & Group Movement.
* [ ] Ticket 4.3: [Programming] Real-Time Turret Target Tracking (Dual-Axis Vector Isolation).
* [ ] Ticket 5: [Programming] Projectile Spawning, Muzzle Vectors, & Combat Triggers.
