# CLAUDE.md - AI Assistant Guide for Godot XR Tools

**Purpose:** This document provides AI assistants (like Claude, ChatGPT, etc.) with comprehensive information about the Godot XR Tools codebase, enabling effective assistance with development, debugging, and feature implementation.

**Last Updated:** 2025-11-16
**Version:** 4.4.1-dev
**Godot Engine:** 4.2+

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Codebase Architecture](#codebase-architecture)
3. [Key Conventions](#key-conventions)
4. [Development Workflows](#development-workflows)
5. [Component Reference](#component-reference)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [Troubleshooting](#troubleshooting)
9. [Resources](#resources)

---

## Quick Start

### Repository Overview

**What is this?** A comprehensive VR/AR toolkit for Godot Engine 4.2+, providing hands, player movement, object interaction, UI elements, and effects.

**Repository Structure:**
```
godot-xr-tools/
├── addons/godot-xr-tools/    # The plugin (this is what users install)
├── scenes/                   # Demo scenes (17 examples)
├── assets/                   # Demo assets
├── build/                    # Build artifacts
└── .github/workflows/        # CI/CD
```

**Key Files to Know:**
- `addons/godot-xr-tools/plugin.gd` - Main plugin entry point
- `project.godot` - Demo project configuration
- `VERSIONS.md` - Complete changelog
- `README.md` - User-facing documentation

### First Steps for AI Assistants

When asked to help with this codebase:

1. **Determine the scope:** Is the request about the plugin itself or the demo scenes?
2. **Check recent changes:** Review `VERSIONS.md` and recent commits
3. **Understand the component:** Identify which of the 9 main components is affected
4. **Follow conventions:** See [Key Conventions](#key-conventions)
5. **Test appropriately:** Use relevant demo scenes

---

## Codebase Architecture

### High-Level Design Principles

1. **Modular Plugin System**
   - Self-contained addon in `addons/godot-xr-tools/`
   - No dependencies on demo scenes
   - Users can install just the addon

2. **Signal-Driven Communication**
   - Components emit signals for state changes
   - Loose coupling between systems
   - Example: `picked_up`, `dropped`, `has_grabbed`

3. **Provider Pattern**
   - Movement systems are pluggable providers
   - All inherit from `XRToolsMovementProvider`
   - Executed by priority order

4. **Priority-Based Overrides**
   - Hand poses use priority stacks
   - Higher priority wins
   - Allows complex interactions without conflicts

5. **Physics Layer Organization**
   - 23 defined physics layers
   - See `project.godot` layers 1-23
   - Critical for collision detection

### Component Architecture (9 Major Systems)

```
Godot XR Tools Plugin
│
├── 1. HANDS                    (Hand models, animations, physics)
│   ├── XRToolsHand             (Animated hand controller)
│   ├── XRToolsCollisionHand    (Physics-based hand)
│   └── XRToolsPhysicsHand      (Advanced physics)
│
├── 2. FUNCTIONS                (Pluggable mechanics, 14 movement providers)
│   ├── Core Functions
│   │   ├── XRToolsFunctionPickup
│   │   ├── XRToolsFunctionPointer
│   │   └── XRToolsFunctionTeleport
│   └── Movement Providers
│       ├── XRToolsMovementDirect
│       ├── XRToolsMovementJump
│       ├── XRToolsMovementClimb
│       └── [11 more...]
│
├── 3. PLAYER                   (Player body and movement coordination)
│   └── XRToolsPlayerBody       (CharacterBody3D with physics)
│
├── 4. OBJECTS                  (Interactive and pickable objects)
│   ├── XRToolsPickable         (Base pickable object)
│   ├── XRToolsSnapZone         (Object containers)
│   ├── Grab Points             (5 types)
│   │   ├── XRToolsGrabPoint
│   │   ├── XRToolsGrabPointHand
│   │   └── [3 more...]
│   └── XRToolsGrabDriver       (Active grab management)
│
├── 5. INTERACTABLES            (UI elements)
│   ├── XRToolsInteractableSlider
│   ├── XRToolsInteractableHinge
│   └── [3 more...]
│
├── 6. EFFECTS                  (Visual effects)
│   ├── Fade effect
│   └── Vignette effect
│
├── 7. AUDIO                    (Sound system)
│   ├── AreaAudio
│   └── SurfaceAudio
│
├── 8. RUMBLE                   (Haptic feedback)
│   └── XRToolsRumbleManager    (Autoloaded singleton)
│
└── 9. STAGING                  (Scene loading system)
    ├── XRToolsStaging
    └── LoadingScreen
```

### Data Flow Examples

#### Picking Up an Object

```
1. Player hand enters pickup range
   ├─> XRToolsFunctionPickup detects target
   ├─> Calculates closest grab point (fitness-based)
   └─> Emits has_picked_up signal

2. Grab point selected
   ├─> XRToolsGrabPointHand chosen
   ├─> Hand pose applied (if specified)
   └─> XRToolsGrabDriver created

3. Object grabbed
   ├─> XRToolsPickable.picked_up() called
   ├─> Physics state saved
   ├─> RigidBody3D set to frozen
   ├─> Collision layers changed to layer 17
   └─> grabbed signal emitted

4. Object follows hand
   ├─> XRToolsGrabDriver updates transform
   ├─> Collision exceptions prevent hand clipping
   └─> Velocity averaged for throw physics

5. Object released
   ├─> XRToolsPickable.dropped() called
   ├─> Physics state restored
   ├─> Velocity applied for throw
   ├─> dropped signal emitted
   └─> XRToolsGrabDriver removed
```

#### Movement Provider Execution

```
Each physics frame:
1. XRToolsPlayerBody._physics_process(delta)
   ├─> Gathers all nodes in "movement_providers" group
   ├─> Sorts by 'order' property
   ├─> Calls physics_movement(delta, player_body, disabled) on each
   └─> Applies accumulated velocity to CharacterBody3D

Provider responsibilities:
├─> Check if enabled
├─> Read controller input
├─> Calculate movement vector
├─> Modify player_body velocity/position
└─> Return true if handled, false if passed to next provider
```

---

## Key Conventions

### Naming Conventions

#### Class Names
- **Format:** `XRTools<PascalCaseName>`
- **Examples:**
  - `XRToolsPickable`
  - `XRToolsMovementProvider`
  - `XRToolsPlayerBody`
  - `XRToolsInteractableSlider`

#### File Names
- **Format:** `snake_case_name.gd` or `snake_case_name.tscn`
- **Examples:**
  - `function_pickup.gd`
  - `movement_direct.gd`
  - `player_body.gd`
  - `interactable_slider.gd`

#### Signal Names
- **Format:** `snake_case_past_tense` or `snake_case_present`
- **Examples:**
  - `picked_up`
  - `dropped`
  - `has_picked_up`
  - `has_dropped`
  - `grabbed`
  - `released`

#### Property Names
- **Format:** `snake_case`
- **Examples:**
  - `pickup_distance`
  - `ranged_grab_method`
  - `grip_threshold`
  - `player_height`

### Code Style

#### Type Hints (REQUIRED)

```gdscript
# Always use type hints
var player_body : XRToolsPlayerBody
var velocity : Vector3
var distance : float = 1.0

# Function signatures
func pickup_object(target : XRToolsPickable) -> void:
    pass

func get_closest_point() -> XRToolsGrabPoint:
    return null
```

#### Export Variables

```gdscript
# Use groups and descriptions
@export_group("Pickup Settings")
@export var enabled : bool = true
@export var pickup_distance : float = 0.3
@export_range(0.0, 10.0) var ranged_distance : float = 5.0

@export_group("Physics Layers")
@export_flags_3d_physics var collision_mask : int = 0b1111
```

#### Signals

```gdscript
# Define at top of class
signal picked_up(what : XRToolsPickable)
signal dropped
signal has_grabbed(target : Node3D, at_point : Vector3)

# Emit with typed parameters
picked_up.emit(pickable_object)
```

#### Node References

```gdscript
# Use @onready for node references
@onready var hand : XRToolsHand = $Hand
@onready var collision_shape : CollisionShape3D = $CollisionShape3D

# Cache expensive lookups
var _player_body : XRToolsPlayerBody

func _ready() -> void:
    _player_body = XRTools.find_xr_ancestor(self, "*", "XRToolsPlayerBody")
```

### Physics Layers (Critical)

```gdscript
# Always use defined layers from project.godot
# See project.godot lines 57-70

const LAYER_STATIC_WORLD : int = 1      # Bit 0
const LAYER_DYNAMIC_WORLD : int = 2     # Bit 1
const LAYER_PICKABLE : int = 3          # Bit 2
const LAYER_WALL_WALKING : int = 4      # Bit 3
const LAYER_GRAPPLING : int = 5         # Bit 4
const LAYER_HELD_OBJECTS : int = 17     # Bit 16
const LAYER_PLAYER_HANDS : int = 18     # Bit 17
const LAYER_GRAB_HANDLES : int = 19     # Bit 18
const LAYER_PLAYER_BODY : int = 20      # Bit 19
const LAYER_POINTABLE : int = 21        # Bit 20
const LAYER_HAND_POSE_AREAS : int = 22  # Bit 21
const LAYER_UI_OBJECTS : int = 23       # Bit 22

# Example usage
collision_layer = 1 << (LAYER_PICKABLE - 1)  # Set to layer 3
collision_mask = (1 << (LAYER_PLAYER_HANDS - 1)) | (1 << (LAYER_STATIC_WORLD - 1))
```

### Signal Patterns

#### Dual Target Pattern (Pointer Events)

```gdscript
# Events fired on BOTH pointer and target
signal pointer_pressed(event : XRToolsPointerEvent)
signal pointer_released(event : XRToolsPointerEvent)

# Target receives:
func _on_pointer_pressed(event : XRToolsPointerEvent) -> void:
    pass

# Pointer receives:
func _on_target_pressed(event : XRToolsPointerEvent) -> void:
    pass
```

#### State Change Pattern

```gdscript
# Emit before and after state changes
signal picking_up(target : XRToolsPickable)  # Before
signal picked_up(target : XRToolsPickable)   # After

func pickup(target : XRToolsPickable) -> void:
    picking_up.emit(target)
    # ... do pickup logic ...
    picked_up.emit(target)
```

### Group Membership

```gdscript
# Movement providers MUST be in group
add_to_group("movement_providers")

# Set execution order
@export var order : int = 10
```

---

## Development Workflows

### Making Changes to the Plugin

#### 1. Identify Component

```bash
# Locate the relevant file
# Example: Modifying pickup behavior
# File: addons/godot-xr-tools/functions/function_pickup.gd
```

#### 2. Read Related Code

```bash
# Understand dependencies
# For pickup, read:
# - addons/godot-xr-tools/objects/pickable.gd
# - addons/godot-xr-tools/objects/grab_points/grab_point.gd
# - addons/godot-xr-tools/objects/grab_points/grab_driver.gd
```

#### 3. Check Demo Scenes

```bash
# Find relevant demo
# For pickup changes, test with:
# - scenes/pickable_demo/
# - scenes/interactables_demo/
```

#### 4. Make Changes

```gdscript
# Follow conventions
# Use type hints
# Add comments for complex logic
# Preserve backward compatibility when possible
```

#### 5. Test

```bash
# Run the demo project
# Test specific demo scenes
# Test without VR headset (desktop support)
# Check for errors in console
```

#### 6. Document

```bash
# Update VERSIONS.md if adding features
# Add inline comments
# Update online docs if major change
```

### Adding a New Movement Provider

Example: Adding a "Dash" movement provider

#### 1. Create File

```bash
# Location: addons/godot-xr-tools/functions/movement_dash.gd
```

#### 2. Implement Base Class

```gdscript
@tool
class_name XRToolsMovementDash
extends XRToolsMovementProvider

## XR Tools Movement Provider for Dashing
##
## This script provides dash/sprint boost functionality

# Dash settings
@export var dash_speed : float = 10.0
@export var dash_duration : float = 0.5
@export var cooldown : float = 2.0

# State
var _dash_time : float = 0.0
var _cooldown_time : float = 0.0

func _ready() -> void:
    # Must be in movement_providers group
    add_to_group("movement_providers")

func physics_movement(delta: float, player_body: XRToolsPlayerBody, disabled: bool):
    # Skip if disabled
    if disabled or !enabled:
        return

    # Update cooldown
    if _cooldown_time > 0.0:
        _cooldown_time -= delta
        return

    # Check for dash input (example: grip button)
    var controller := XRHelpers.get_xr_controller(self)
    if !controller:
        return

    var grip_pressed := controller.is_button_pressed("grip_click")

    if grip_pressed and _dash_time <= 0.0:
        # Start dash
        _dash_time = dash_duration
        _cooldown_time = cooldown

    # Apply dash
    if _dash_time > 0.0:
        _dash_time -= delta
        var dash_direction := -player_body.global_transform.basis.z
        player_body.velocity += dash_direction * dash_speed * delta
```

#### 3. Add to Demo Scene

```bash
# Add as child of XRController3D in test scene
# Set order property appropriately
# Test with demo
```

#### 4. Update Documentation

```bash
# Add entry to VERSIONS.md
# Update online docs
# Add demo scene if complex
```

### Fixing a Bug

#### 1. Reproduce

```bash
# Use relevant demo scene
# Identify exact steps to reproduce
# Check console for errors
```

#### 2. Locate Code

```bash
# Use grep/search to find relevant code
# Example: Finding grab-related code
grep -r "grab" addons/godot-xr-tools/objects/
```

#### 3. Understand Context

```bash
# Read surrounding code
# Check signal connections
# Understand data flow
```

#### 4. Fix

```gdscript
# Make minimal change
# Add null checks if needed
# Preserve existing behavior when possible
```

#### 5. Test

```bash
# Verify bug is fixed
# Test edge cases
# Run all related demos
```

#### 6. Document

```bash
# Add comment explaining fix
# Update VERSIONS.md
# Reference issue number if applicable
```

---

## Component Reference

### 1. Hands System

**Location:** `addons/godot-xr-tools/hands/`

**Key Classes:**

#### XRToolsHand (hands/hand.gd)

```gdscript
class_name XRToolsHand
extends Node3D

# Core functionality:
# - Animated hand mesh with BlendTree
# - Grip/trigger animation (parameters: Grip, Trigger)
# - Pose override system with priorities
# - Target override for hand position
# - Automatic world_scale synchronization

# Key properties:
@export var hand : HandTracker.Hands  # LEFT or RIGHT
@export var grip_threshold : float = 0.2

# Key signals:
signal hand_scale_changed(scale : float)

# Key methods:
func add_pose_override(priority : int, pose : XRToolsHandPoseSettings) -> void
func remove_pose_override(pose : XRToolsHandPoseSettings) -> void
func set_target_override(target : Node3D, priority : int) -> void
func clear_target_override() -> void
```

**Usage Example:**

```gdscript
# Get hand reference
var hand : XRToolsHand = $XRController3D/Hand

# Override pose
var custom_pose : XRToolsHandPoseSettings = preload("res://poses/fist.tres")
hand.add_pose_override(100, custom_pose)

# Later remove
hand.remove_pose_override(custom_pose)
```

### 2. Functions System

**Location:** `addons/godot-xr-tools/functions/`

#### XRToolsMovementProvider (functions/movement_provider.gd)

```gdscript
class_name XRToolsMovementProvider
extends Node

# Base class for all movement providers
# MUST be in "movement_providers" group
# Executed in order by player_body

@export var enabled : bool = true
@export var order : int = 10

# Override this method
func physics_movement(delta: float, player_body: XRToolsPlayerBody, disabled: bool):
    # Return true if handled, false to pass to next provider
    pass
```

#### XRToolsFunctionPickup (functions/function_pickup.gd)

```gdscript
class_name XRToolsFunctionPickup
extends Node3D

# Handles object pickup with one or two hands

# Key properties:
@export var enabled : bool = true
@export var pickup_distance : float = 0.3
@export var ranged_distance : float = 5.0
@export var ranged_grab_method : RangedMethod = RangedMethod.LERP

enum RangedMethod {
    NONE,   # No ranged grab
    SNAP,   # Instant snap to hand
    LERP    # Smooth lerp to hand
}

# Key signals:
signal has_picked_up(what : Node3D)
signal has_dropped

# State tracking:
var picked_up_object : Node3D  # Currently held object
var closest_object : Node3D     # Nearest pickable

# Key methods:
func drop_object() -> void
func is_gripping() -> bool
```

**Usage Example:**

```gdscript
# Check if hand is holding something
var pickup : XRToolsFunctionPickup = $XRController3D/Pickup
if pickup.picked_up_object:
    print("Holding: ", pickup.picked_up_object.name)

# Force drop
pickup.drop_object()

# Connect to signals
pickup.has_picked_up.connect(_on_picked_up)
pickup.has_dropped.connect(_on_dropped)
```

### 3. Objects System

**Location:** `addons/godot-xr-tools/objects/`

#### XRToolsPickable (objects/pickable.gd)

```gdscript
class_name XRToolsPickable
extends RigidBody3D

# Base class for all grabbable objects

# Key properties:
@export var enabled : bool = true
@export var press_to_hold : bool = true
@export var ranged_grab_method : RangedMethod = RangedMethod.LERP
@export var second_hand_grab : SecondHandGrab = SecondHandGrab.SECOND

enum SecondHandGrab {
    IGNORE,  # Ignore second hand
    SWAP,    # Swap to second hand
    SECOND   # Two-handed grab
}

# Key signals:
signal picked_up(pickable : XRToolsPickable)
signal dropped(pickable : XRToolsPickable)
signal grabbed(pickable : XRToolsPickable, by : Node3D)
signal released(pickable : XRToolsPickable, by : Node3D)

# State:
var is_picked_up : bool  # Currently held
var picked_up_by : Node3D  # Pickup function holding this

# Key methods:
func pick_up(by : Node3D, with_controller : XRController3D) -> void
func drop() -> void
func request_grab(grabber : Grabber, target_point : XRToolsGrabPoint) -> void
func release() -> void
```

**Usage Example:**

```gdscript
# Make an object pickable
extends XRToolsPickable

func _ready() -> void:
    # Connect signals
    picked_up.connect(_on_picked_up)
    dropped.connect(_on_dropped)

func _on_picked_up(pickable : XRToolsPickable) -> void:
    print("I was picked up!")
    # Change color, play sound, etc.

func _on_dropped(pickable : XRToolsPickable) -> void:
    print("I was dropped!")
```

#### XRToolsGrabPoint (objects/grab_points/grab_point.gd)

```gdscript
class_name XRToolsGrabPoint
extends Marker3D

# Defines where/how an object can be grabbed

# Key properties:
@export var enabled : bool = true

# Key methods:
func get_grab_transform(hand : XRToolsHand) -> Transform3D
func can_grab(hand : XRToolsHand) -> bool
func get_fitness(hand_global_position : Vector3) -> float  # Lower is better
```

**Grab Point Types:**

1. **XRToolsGrabPoint** - Basic grab marker
2. **XRToolsGrabPointHand** - Hand-specific with pose
3. **XRToolsGrabPointSnap** - Snap-zone compatible
4. **XRToolsGrabPointRedirect** - Redirects to another point

**Usage Example:**

```gdscript
# Add grab points to a pickable object
# Scene structure:
# PickableObject (XRToolsPickable)
#   ├─ MeshInstance3D
#   ├─ CollisionShape3D
#   ├─ GrabPointTop (XRToolsGrabPointHand)
#   └─ GrabPointSide (XRToolsGrabPointHand)

# The system automatically selects closest grab point
```

### 4. Player System

**Location:** `addons/godot-xr-tools/player/`

#### XRToolsPlayerBody (player/player_body.gd)

```gdscript
class_name XRToolsPlayerBody
extends CharacterBody3D

# Central player physics and movement coordination

# Key properties:
@export var player_height : float = 1.85
@export var player_height_min : float = 0.6
@export var player_height_max : float = 2.5
@export var enabled : bool = true

# Key signals:
signal player_jumped()
signal player_moved(delta : float)
signal player_teleported(delta : Vector3)
signal player_bounced(collider : Node, magnitude : float)

# State:
var on_ground : bool  # Is player grounded
var ground_control_velocity : Vector2  # Ground-based movement

# Key methods:
func move_player(delta : float) -> void
func request_jump(skip_permission : bool) -> bool
```

**Usage Example:**

```gdscript
# Find player body from any node
var player_body : XRToolsPlayerBody = XRTools.find_xr_ancestor(self, "*", "XRToolsPlayerBody")

# Check if grounded
if player_body.on_ground:
    print("Player is on the ground")

# Request jump
player_body.request_jump(false)
```

### 5. Interactables System

**Location:** `addons/godot-xr-tools/interactables/`

#### XRToolsInteractableSlider (interactables/interactable_slider.gd)

```gdscript
class_name XRToolsInteractableSlider
extends XRToolsInteractableHandleDriven

# Linear slider UI element

# Key properties:
@export var slider_limit_min : float = 0.0
@export var slider_limit_max : float = 1.0
@export var slider_steps : int = 0  # 0 = smooth
@export var default_position : float = 0.5

# Key signals:
signal slider_moved(position : float)

# State:
var slider_position : float  # Current position (0.0 - 1.0)
```

**Usage Example:**

```gdscript
# Create volume slider
var slider : XRToolsInteractableSlider = $VolumeSlider
slider.slider_moved.connect(_on_volume_changed)

func _on_volume_changed(position : float) -> void:
    AudioServer.set_bus_volume_db(0, linear_to_db(position))
```

---

## Common Tasks

### Task 1: Add a New Pickable Object

```gdscript
# 1. Create scene
# MyPickable.tscn
# Root: Node3D (type: XRToolsPickable)

# 2. Add mesh and collision
# MyPickable
#   ├─ MeshInstance3D
#   ├─ CollisionShape3D (for RigidBody3D physics)
#   └─ GrabPoint (XRToolsGrabPoint)

# 3. Configure pickable properties
# In inspector:
# - Enable: true
# - Ranged Grab Method: LERP
# - Press To Hold: true
# - Collision Layer: 3 (Pickable Objects)
# - Collision Mask: 1, 2 (Static, Dynamic World)

# 4. Optional: Add script for custom behavior
extends XRToolsPickable

func _ready() -> void:
    super._ready()
    picked_up.connect(_on_picked_up)

func _on_picked_up(_pickable : XRToolsPickable) -> void:
    $MeshInstance3D.material_override = preload("res://materials/highlighted.tres")
```

### Task 2: Create Custom Hand Pose

```gdscript
# 1. Create hand pose resource
# File: res://poses/my_pose.tres
# Type: XRToolsHandPoseSettings

# 2. Set finger rotations
# Use the editor to adjust:
# - Thumb rotation
# - Index rotation
# - Middle rotation
# - Ring rotation
# - Little rotation

# 3. Apply to grab point
var grab_point : XRToolsGrabPointHand = $GrabPoint
grab_point.hand_pose = preload("res://poses/my_pose.tres")

# 4. Apply temporarily from code
var hand : XRToolsHand = $XRController3D/Hand
var pose : XRToolsHandPoseSettings = preload("res://poses/my_pose.tres")
hand.add_pose_override(100, pose)  # Priority 100

# Remove later
hand.remove_pose_override(pose)
```

### Task 3: Add Teleportation to a Scene

```gdscript
# 1. Ensure player has teleport function
# XRController3D (usually right hand)
#   └─ FunctionTeleport (XRToolsFunctionTeleport)

# 2. Configure teleport settings
# In inspector:
# - Enabled: true
# - Button: "trigger_click" or "by_button"
# - Valid Layers: 1 (Static World)
# - Max Distance: 10.0

# 3. Add teleport targets
# Create Area3D with XRToolsTeleportArea script
# Set collision layer to 21 (Pointable Objects)

# 4. Mark valid surfaces
# Any mesh with collision on layer 1 is valid target
# Or use specific XRToolsTeleportArea for controlled spots
```

### Task 4: Debug Pickup Issues

```gdscript
# Common issues and solutions:

# Issue: Object won't pick up
# Check:
# 1. Is object a XRToolsPickable?
# 2. Is enabled = true?
# 3. Collision layer = 3 (Pickable Objects)?
# 4. Does hand have XRToolsFunctionPickup?
# 5. Is pickup enabled?
# 6. Is object in range (default 0.3m)?

# Debug code:
func _process(_delta : float) -> void:
    var pickup : XRToolsFunctionPickup = $XRController3D/Pickup
    if pickup.closest_object:
        print("Closest: ", pickup.closest_object.name)
        print("Distance: ", pickup.closest_object.global_position.distance_to(global_position))

# Issue: Object picks up but won't drop
# Check:
# 1. Is trigger/grip releasing?
# 2. press_to_hold setting?
# 3. Check console for errors

# Issue: Object doesn't snap to hand correctly
# Check:
# 1. Grab point position/rotation
# 2. Is grab point a child of pickable?
# 3. Try XRToolsGrabPointSnap for exact positioning
```

### Task 5: Add Custom Movement Provider

See [Adding a New Movement Provider](#adding-a-new-movement-provider) above.

---

## Testing Guidelines

### Manual Testing (Primary Method)

Since there's no automated test suite, thorough manual testing is critical.

#### 1. Test Matrix

For each change, test:

**Platforms:**
- [ ] Desktop (non-VR mode)
- [ ] PCVR (if available)
- [ ] Standalone VR (Quest, Pico if available)

**Scenarios:**
- [ ] Relevant demo scene
- [ ] Edge cases
- [ ] Interaction with other systems

#### 2. Demo Scene Testing

```bash
# Run demo project
# Test relevant scenes:

# For pickup changes:
- scenes/pickable_demo/
- scenes/interactables_demo/

# For movement changes:
- scenes/basic_movement_demo/
- scenes/climbing_gliding_demo/
- scenes/teleport_demo/

# For pointer changes:
- scenes/pointer_demo/
- scenes/poke_demo/
```

#### 3. Console Monitoring

```gdscript
# Watch for:
# - Errors (red)
# - Warnings (yellow)
# - Performance issues

# Enable verbose logging if needed:
func _ready() -> void:
    print("XRToolsPickable initialized: ", name)
    print("  Enabled: ", enabled)
    print("  Layer: ", collision_layer)
```

#### 4. Physics Debugging

```gdscript
# Use Godot's built-in physics debugging
# Project > Project Settings > Debug > Shapes
# - Visible Collision Shapes: On
# - Visible Paths: On

# Or via code:
func _ready() -> void:
    get_tree().debug_collisions_hint = true
```

#### 5. Desktop Testing

```gdscript
# Test without VR headset:
# - Uses desktop movement providers
# - Mouse acts as pointer
# - Keyboard for movement

# Desktop controls (default):
# - WASD: Movement
# - Mouse: Look
# - Left Click: Trigger (pickup)
# - Shift: Sprint
# - Ctrl: Crouch
```

### Performance Testing

```gdscript
# Monitor performance:
# View > FPS
# Should maintain headset refresh rate (72Hz, 90Hz, 120Hz)

# Profile if needed:
# Debug > Start Profiling

# Common bottlenecks:
# - Too many collision checks
# - Expensive signal connections
# - Force update transforms
```

---

## Troubleshooting

### Common Errors and Solutions

#### Error: "XRToolsPlayerBody not found"

```gdscript
# Cause: Player body not in scene tree
# Solution: Ensure XROrigin3D has XRToolsPlayerBody as child

# Correct hierarchy:
XROrigin3D
├─ XRCamera3D
├─ XRController3D (Left)
├─ XRController3D (Right)
└─ XRToolsPlayerBody
```

#### Error: "Cannot pick up object"

```gdscript
# Debug checklist:
# 1. Check object type
var obj = $Object
print(obj is XRToolsPickable)  # Should be true

# 2. Check collision layers
print("Object layer: ", obj.collision_layer)  # Should be 4 (layer 3)
print("Hand mask: ", $Hand/Pickup.collision_mask)  # Should include bit 2

# 3. Check distance
var distance = obj.global_position.distance_to($Hand.global_position)
print("Distance: ", distance)  # Should be < pickup_distance

# 4. Check enabled state
print("Pickable enabled: ", obj.enabled)
print("Pickup enabled: ", $Hand/Pickup.enabled)
```

#### Error: "Hands not visible"

```gdscript
# Possible causes:
# 1. Hand scene not loaded
# 2. OpenXR plugin not installed
# 3. XR interface not initialized

# Debug:
func _ready() -> void:
    var xr_interface = XRServer.find_interface("OpenXR")
    if xr_interface:
        print("OpenXR found: ", xr_interface.is_initialized())
    else:
        print("OpenXR not found - install from asset library")
```

#### Error: "Movement not working"

```gdscript
# Check:
# 1. Movement provider in correct group
print($MovementDirect.is_in_group("movement_providers"))

# 2. PlayerBody present
var player_body = XRTools.find_xr_ancestor(self, "*", "XRToolsPlayerBody")
print("Player body: ", player_body)

# 3. Provider enabled
print("Provider enabled: ", $MovementDirect.enabled)

# 4. Order property set
print("Order: ", $MovementDirect.order)
```

#### Error: "Grab points not working"

```gdscript
# Check:
# 1. Grab point is child of pickable
# 2. Grab point enabled
# 3. Grab point type correct

# Debug grab point selection:
func _process(_delta : float) -> void:
    var pickable : XRToolsPickable = $Pickable
    var hand_pos = $Hand.global_position

    for child in pickable.get_children():
        if child is XRToolsGrabPoint:
            var fitness = child.get_fitness(hand_pos)
            print(child.name, " fitness: ", fitness)
```

### Performance Issues

```gdscript
# Issue: Low framerate

# Check:
# 1. Too many pickables (>100)?
# 2. Complex collision shapes?
# 3. Expensive _process loops?

# Solutions:
# 1. Use collision layers to reduce checks
# 2. Simplify collision shapes
# 3. Use _physics_process only when needed
# 4. Cache expensive lookups

# Example optimization:
# Before:
func _process(_delta : float) -> void:
    var player = XRTools.find_xr_ancestor(self, "*", "XRToolsPlayerBody")
    # ... use player ...

# After:
var _player_body : XRToolsPlayerBody

func _ready() -> void:
    _player_body = XRTools.find_xr_ancestor(self, "*", "XRToolsPlayerBody")

func _process(_delta : float) -> void:
    # Use cached _player_body
```

### Debugging Tips

```gdscript
# 1. Use breakpoints in Godot debugger
# 2. Print statements strategically
# 3. Use @warning_ignore for known issues
# 4. Check signal connections in Remote tab
# 5. Use call stack to trace execution

# Useful debug prints:
print("Node path: ", get_path())
print("Global pos: ", global_position)
print("Transform: ", global_transform)
print("Parent: ", get_parent())
print("Children: ", get_children())
print_stack()  # Print call stack
```

---

## Resources

### Documentation

- **Online Docs:** https://godotvr.github.io/godot-xr-tools/
- **Repository:** https://github.com/GodotVR/godot-xr-tools
- **Godot XR Docs:** https://docs.godotengine.org/en/stable/tutorials/xr/
- **OpenXR Plugin:** https://github.com/GodotVR/godot_openxr

### Videos & Tutorials

- **Bastiaan Olij YouTube:** https://www.youtube.com/BastiaanOlij
- **Malcolm Nixon YouTube:** https://www.youtube.com/user/MalcolmANixon
- **Custom Hand Poses:** https://youtube.com/playlist?list=PLBpYNPEE9RKiB7Rnn1tDpMO5wQEG0WnUt

### Community

- **Godot Forum:** https://forum.godotengine.org/
- **Discord:** Godot XR channel
- **GitHub Issues:** https://github.com/GodotVR/godot-xr-tools/issues

### Key Files Reference

| File | Purpose | Lines |
|------|---------|-------|
| `addons/godot-xr-tools/plugin.gd` | Plugin entry point | ~200 |
| `addons/godot-xr-tools/functions/function_pickup.gd` | Pickup mechanics | ~500 |
| `addons/godot-xr-tools/objects/pickable.gd` | Pickable object base | ~400 |
| `addons/godot-xr-tools/player/player_body.gd` | Player physics | ~600 |
| `addons/godot-xr-tools/hands/hand.gd` | Hand controller | ~400 |
| `addons/godot-xr-tools/functions/movement_provider.gd` | Movement base | ~100 |

### GDScript Reference

- **Type Hints:** https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html
- **Signals:** https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html
- **Exports:** https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html
- **Groups:** https://docs.godotengine.org/en/stable/tutorials/scripting/groups.html

---

## Appendix: Quick Reference

### Most Common Tasks

1. **Find player body from any node:**
   ```gdscript
   var player = XRTools.find_xr_ancestor(self, "*", "XRToolsPlayerBody")
   ```

2. **Find controller:**
   ```gdscript
   var controller = XRHelpers.get_xr_controller(self)
   ```

3. **Check button press:**
   ```gdscript
   var controller : XRController3D = XRHelpers.get_xr_controller(self)
   if controller.is_button_pressed("trigger_click"):
       # ...
   ```

4. **Emit haptic rumble:**
   ```gdscript
   XRToolsRumbleManager.add(RumbleEvent.new(controller, 0.5, 0.1))
   ```

5. **Add movement provider:**
   ```gdscript
   @export var order : int = 10

   func _ready() -> void:
       add_to_group("movement_providers")
   ```

### Physics Layer Cheatsheet

```gdscript
# Set single layer
collision_layer = 1 << 2  # Layer 3

# Set multiple layers
collision_layer = (1 << 0) | (1 << 1)  # Layers 1 and 2

# Check layer
if collision_layer & (1 << 2):  # Check if layer 3 is set
    pass

# Layer names (1-indexed):
# 1: Static World
# 2: Dynamic World
# 3: Pickable Objects
# 17: Held Objects
# 18: Player Hands
# 20: Player Body
# 21: Pointable Objects
# 23: UI Objects
```

### Signal Connections

```gdscript
# Connect signal
picked_up.connect(_on_picked_up)

# Connect with parameters
picked_up.connect(_on_picked_up.bind(extra_param))

# Disconnect
picked_up.disconnect(_on_picked_up)

# One-shot connection
picked_up.connect(_on_picked_up, CONNECT_ONE_SHOT)
```

---

## Version History

- **2025-11-16:** Initial CLAUDE.md creation (v4.4.1-dev)

---

## Contributing

When contributing to this codebase:

1. **Follow conventions** in this document
2. **Test thoroughly** using demo scenes
3. **Update VERSIONS.md** for user-facing changes
4. **Add inline comments** for complex logic
5. **Preserve backward compatibility** when possible
6. **Run gdlint** before committing

For questions:
- Check online docs first
- Search GitHub issues
- Ask in Godot XR Discord

---

**This document is maintained for AI assistants. For user documentation, see README.md and https://godotvr.github.io/godot-xr-tools/**
