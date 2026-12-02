# Aeroengine Explorer

> **Document status:** Planning draft. Listed features, measurements, and targets are proposals unless confirmed in the working application. This is an independent educational project and is not affiliated with Boeing or another aerospace company.

## Technical Architecture Document

**Version:** 1.0  
**Date:** August 2026  

---

## 1. ARCHITECTURE OVERVIEW

### 1.1 System Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    Application Entry Point               │
│                   (index.html + CSS + JS)                │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
   ┌────▼────────┐        ┌──────▼──────┐
   │  HTML/CSS   │        │  JavaScript  │
   │   Framework │        │   Modules    │
   └────┬────────┘        └──────┬───────┘
        │                        │
        │                   ┌────┴──────────────────────┐
        │                   │                           │
        │              ┌────▼────────┐          ┌───────▼──────┐
        │              │ Initialization          │ Runtime Loop │
        │              │ & Boot                  │ (Animation)  │
        │              └────┬────────┘          └───────┬───────┘
        │                   │                           │
        │            ┌──────┴───────┐          ┌────────┴─────┐
        │            │              │          │              │
        │       ┌────▼────┐   ┌─────▼──┐  ┌───▼──────┐  ┌────▼────┐
        │       │DOM Setup│   │Bootstrap   │Input    │  │Update   │
        │       │Listeners│   │Three.js    │Handler  │  │Loop     │
        │       └─────────┘   └─────┬──┘   └────────┘  └────┬────┘
        │                            │                       │
        │              ┌─────────────┴───────────────────┐  │
        │              │                                 │  │
        │         ┌────▼─────┐    ┌────────────┐   ┌────▼──▼─┐
        │         │  Renderer │    │  Simulation │   │ UI/HUD  │
        │         │  (Three.js)   │  (FADEC)   │   │Telemetry│
        │         └────┬─────┘    └────┬───────┘   └────┬────┘
        │              │               │                │
        └──────────────┴───────────────┴────────────────┘
                       │
              ┌────────▼────────┐
              │   DOM Updates   │
              │  (React to User)│
              └─────────────────┘
```

### 1.2 Layer Architecture

```
PRESENTATION LAYER
├─ UI Framework (HTML/CSS)
├─ glassmorphism panels
├─ responsive layout grid
└─ theme system

INTERACTION LAYER
├─ event handlers
├─ keyboard input
├─ touch gestures
└─ mouse/pointer events

APPLICATION LAYER
├─ Camera Controller
├─ View Mode Manager
├─ Component Selection
└─ UI State Management

GRAPHICS LAYER
├─ Three.js Scene
├─ Geometry Generator
├─ Material System
├─ Lighting Setup
└─ Post-Processing

SIMULATION LAYER
├─ FADEC Engine Control
├─ Parameter Simulation
├─ Airflow Visualization
└─ Telemetry Collection

RENDERING LAYER
├─ WebGL Renderer
├─ Shader System
├─ Texture Management
└─ Performance Optimization
```

---

## 2. MODULE ARCHITECTURE

### 2.1 High-Level Module Diagram

```
┌──────────────────────────────────────────────────────┐
│              APPLICATION MODULE                      │
│  (Initialization, State, Lifecycle)                  │
└──────────────────────────────────────────────────────┘
           │
    ┌──────┼──────┬───────────┬──────────────┐
    │      │      │           │              │
┌───▼──┐ ┌─▼───┐ ┌▼────────┐ ┌▼────────┐ ┌──▼──────┐
│Scene │ │Input│ │  Camera │ │  View   │ │Telemetry│
│Setup │ │Ctrl │ │  Manager│ │ Manager │ │ System  │
└──┬───┘ └─┬───┘ └───┬────┘ └──┬──────┘ └────┬────┘
   │       │         │         │             │
   │   ┌───┴─┬───┬───┴───┬─────┴──┐          │
   │   │     │   │       │        │          │
┌──▼─┐ │  ┌──▼─┐ │  ┌────▼─┐  ┌──▼──┐       │
│Geo │ │  │UI  │ │  │Engine│  │Anim │    ┌──▼──┐
│metry│ │  │Ctrl│ │  │Sim   │  │Loop │    │Data │
│Gen │ │  │Panl│ │  │FADEC │  │GSAP │    │Hub  │
└──┬─┘ │  └────┘ │  └─────┘   └─────┘    └──┬──┘
   │   │        └────────────────┘            │
   │   │                                      │
┌──▼───▼──────────────┐        ┌──────────────▼───┐
│  Material & Shader  │        │  Event & Observer│
│  System             │        │  Pattern         │
└────────────────────┘        └──────────────────┘
```

### 2.2 Module Interfaces

#### Module: Engine Geometry Generator
```
Input:
  - Engine specs (fan diameter, length, stage count)
  - Material definitions
  - Quality settings (LOD level)

Output:
  - Three.js Group with all components
  - Material references
  - Selection map (component ID → mesh)

Responsibilities:
  - Generate fan geometry
  - Create compressor stages
  - Model turbines and shafts
  - Build combustor chamber
  - Generate exhaust nozzle
  - Apply materials and colors
  - Optimize for performance
```

#### Module: Simulation Engine (FADEC)
```
Input:
  - User throttle input (0.0 - 1.0)
  - Environmental parameters (temp, pressure)
  - Delta time (dt) for frame

Output:
  - Updated engine parameters
  - Component animations/rotations
  - Particle system updates
  - Heat distribution data

Responsibilities:
  - Simulate engine startup/shutdown
  - Control engine parameters (N1, N2, fuel flow)
  - Calculate temperatures and pressures
  - Manage constraints and limits
  - Provide telemetry data
  - Handle failure modes
```

#### Module: Camera Controller
```
Input:
  - Mouse/touch position and movement
  - Keyboard input
  - Camera preset selection

Output:
  - Camera position and rotation
  - View frustum for culling

Responsibilities:
  - Handle orbit rotation
  - Handle pan movement
  - Handle zoom magnification
  - Auto-rotate for presentation
  - Component focus with smooth flight
  - Save/restore view presets
  - Smooth interpolation
```

#### Module: Visualization Modes
```
Input:
  - Selected mode (normal, exploded, wireframe, etc.)
  - Component state data

Output:
  - Material updates
  - Mesh visibility changes
  - Shader modifications
  - Particle system configuration

Responsibilities:
  - Normal rendering mode
  - Exploded view decomposition
  - Wireframe shader switching
  - X-ray transparency setup
  - Section cut plane positioning
  - Blueprint overlay rendering
  - Heat map coloring
  - Airflow visualization
```

#### Module: UI Control Panel
```
Input:
  - Component selection
  - User interactions (buttons, sliders)
  - Application state changes

Output:
  - DOM updates
  - Event emissions to application
  - Style modifications

Responsibilities:
  - Render navigation bar
  - Render sidebar controls
  - Render properties panel
  - Render telemetry dashboard
  - Handle user input
  - Update panel visibility
  - Manage adaptive layout
```

#### Module: Input Manager
```
Input:
  - DOM events (mouse, touch, keyboard)
  - Touch gesture recognition

Output:
  - Normalized input commands
  - Event emissions

Responsibilities:
  - Capture mouse events
  - Capture touch events
  - Capture keyboard events
  - Recognize gestures (pinch, rotate, swipe)
  - Handle mobile vs desktop differences
  - Manage input buffering
```

#### Module: Telemetry System
```
Input:
  - Engine parameter updates (per frame)
  - Component state changes

Output:
  - Formatted telemetry display
  - Data history for graphs
  - Event logging

Responsibilities:
  - Collect real-time parameters
  - Buffer historical data
  - Format for display
  - Compute statistics
  - Record events
  - Export data if needed
```

#### Module: Animation Loop
```
Input:
  - Frame delta time
  - Input events
  - Simulation state

Output:
  - Updated scene state
  - Render commands to WebGL

Responsibilities:
  - Request animation frames
  - Manage frame timing
  - Coordinate all subsystems
  - Handle performance throttling
  - Emit frame callbacks
```

---

## 3. DATA FLOW ARCHITECTURE

### 3.1 Input Data Flow

```
User Input
    │
    ├─ Mouse Events ──────┐
    ├─ Touch Events ──────┤
    ├─ Keyboard Input ────┼──→ Input Manager
    └─ Gestures ──────────┘
                          │
                          ▼
                    Event Handlers
                    (Normalized)
                          │
         ┌────────────────┼────────────────┐
         │                │                │
         ▼                ▼                ▼
    Camera Ctrl    Simulation Ctrl  UI Control Panel
         │                │                │
         └────────────────┼────────────────┘
                          │
                          ▼
                    Application State
```

### 3.2 Simulation Data Flow

```
Throttle Input (0.0-1.0)
         │
         ▼
    FADEC Controller
    ├─ Acceleration
    ├─ N1/N2 Calculation
    ├─ Temperature Modeling
    ├─ Pressure Distribution
    └─ Fuel Flow
         │
         ├─ Engine Parameters ───→ Telemetry
         ├─ Component Rotations ──→ Animation
         └─ Heat Distribution ───→ Visualization
```

### 3.3 Rendering Data Flow

```
Scene State
    │
    ├─ Geometry ────┐
    ├─ Materials ───┤
    ├─ Lighting ────┼──→ Three.js Scene
    ├─ Camera ──────┤
    └─ Particles ───┘
                     │
                     ▼
            WebGL Renderer
                     │
                     ▼
            Fragment Processing
                     │
                     ▼
            Post-Processing
                     │
                     ▼
            Display Output
```

---

## 4. STATE MANAGEMENT

### 4.1 Application State Structure

```javascript
ApplicationState = {
  engine: {
    throttle: 0.0-1.0,
    n1: 0-100%,
    n2: 0-100%,
    temperature: {},
    pressure: {},
    fuelFlow: 0,
    status: 'idle|starting|running|shutdown'
  },
  camera: {
    position: Vector3,
    rotation: Quaternion,
    zoom: 1.0,
    mode: 'orbit|pan|focus'
  },
  ui: {
    selectedComponent: null,
    activeMode: 'normal|exploded|wireframe|...',
    panelState: {
      leftSidebar: true|false,
      rightProperties: true|false,
      bottomTelemetry: true|false
    },
    theme: 'light'
  },
  input: {
    mouse: { x, y, buttons },
    touch: { points: [...] },
    keyboard: { pressed: [...] }
  },
  telemetry: {
    history: [...],
    current: {...}
  }
}
```

### 4.2 State Update Cycle

```
Input Events
    │
    ▼
Update State (Immutably)
    │
    ├─ Engine Simulation
    ├─ Camera Position
    ├─ UI Elements
    └─ Selection
    │
    ▼
Notify Observers
    │
    ├─ Update Renderer
    ├─ Update UI
    └─ Update Telemetry
    │
    ▼
Render Frame
    │
    ▼
Display
```

---

## 5. COMMUNICATION PATTERNS

### 5.1 Observer Pattern (for UI Updates)
```javascript
// Subject (State)
ApplicationState → Emits events

// Observers (Subscribers)
UIController.subscribe('stateChange')
CameraController.subscribe('cameraChange')
SimulationEngine.subscribe('parameterChange')

// Flow:
StateChange → Event Emission → Observer Callbacks → UI Update
```

### 5.2 Command Pattern (for User Actions)
```javascript
// User Input → Command Objects → Handler

UserInput → InputManager → Command {
  type: 'camera.rotate',
  data: { dx, dy }
} → CommandHandler.execute()
```

### 5.3 Factory Pattern (for Component Creation)
```javascript
// Engine geometry creation
GeometryFactory.createFan()
GeometryFactory.createCompressor()
GeometryFactory.createTurbine()
```

### 5.4 Singleton Pattern (for Global Systems)
```javascript
// Single instance for entire app
EngineSimulation (singleton)
CameraController (singleton)
InputManager (singleton)
TelemetrySystem (singleton)
```

---

## 6. RENDERING ARCHITECTURE

### 6.1 Three.js Scene Hierarchy

```
Scene
├─ Camera
│  └─ Perspective camera
├─ Lights
│  ├─ Ambient light (base)
│  ├─ Directional light (key)
│  ├─ Directional light (fill)
│  └─ Point lights (accent)
├─ Engine Group
│  ├─ Intake (Mesh)
│  ├─ Fan (Group)
│  │  ├─ Fan hub
│  │  └─ Fan blades (Instanced)
│  ├─ Compressor stages
│  │  └─ Blade rows (multiple)
│  ├─ Combustor
│  ├─ Turbine stages
│  │  └─ Blade rows (multiple)
│  ├─ Exhaust nozzle
│  └─ Shaft (axial geometry)
├─ Particle Systems
│  ├─ Intake airflow
│  ├─ Combustor flame
│  ├─ Exhaust plume
│  └─ Heat shimmer
├─ Post-processing
│  ├─ EffectComposer
│  ├─ Bloom pass
│  ├─ AO pass
│  └─ Tone mapping
└─ Grid/Blueprint overlay
   └─ Conditional rendering
```

### 6.2 Material System

```
Material Types:
├─ PBR Metallic (fan blades, shaft)
│  ├─ Metallic: 0.9
│  ├─ Roughness: 0.3
│  └─ Normal map: true
├─ Ceramic (turbine blades)
│  ├─ Metallic: 0.1
│  ├─ Roughness: 0.6
│  └─ Heat color mapping
├─ Matte (combustor)
│  ├─ Metallic: 0.0
│  ├─ Roughness: 0.8
│  └─ Emissive: temperature-based
├─ Glass (intake cowl)
│  ├─ Transmission: 0.7
│  ├─ Roughness: 0.1
│  └─ IOR: 1.5
└─ Blueprint (wireframe overlay)
   └─ Wireframe: true
```

### 6.3 Performance Optimization Strategy

```
Level of Detail (LOD)
├─ High: Full geometry, all effects
├─ Medium: Simplified geometry, reduced effects
└─ Low: Minimal geometry, no effects

Frustum Culling
├─ Skip off-screen components
├─ Dynamic frustum update
└─ Culling validation

Instancing
├─ Repeated blade geometry
├─ Instanced rendering
└─ Single draw call

Texture Optimization
├─ WebP format (with PNG fallback)
├─ Compressed mipmaps
└─ Atlasing for UI

Shader Compilation
├─ Pre-compiled shaders
├─ Minimal branching
└─ Optimized math operations
```

---

## 7. INPUT HANDLING ARCHITECTURE

### 7.1 Input Event Flow

```
DOM Event
    │
    ├─ mousedown/mousemove/mouseup
    ├─ touchstart/touchmove/touchend
    ├─ keydown/keyup
    └─ wheel
    │
    ▼
Event Listener (Input Manager)
    │
    ├─ Normalize coordinates
    ├─ Detect gestures
    ├─ Calculate deltas
    └─ Build input state
    │
    ▼
Route to Handler
    │
    ├─ Camera Controller
    ├─ Simulation Controller
    ├─ UI Controller
    └─ Selection Manager
    │
    ▼
Update Application State
    │
    ▼
Render Update
```

### 7.2 Gesture Recognition

```
Touch Events
    │
    ├─ Single touch
    │  └─ Rotate camera (drag)
    ├─ Double tap
    │  └─ Zoom to component
    ├─ Two finger touch
    │  ├─ Pinch → Zoom
    │  └─ Rotate → Orbital rotation
    ├─ Long press
    │  └─ Context menu
    └─ Swipe
       └─ Panel navigation
```

---

## 8. SIMULATION ARCHITECTURE

### 8.1 FADEC Control Loop

```
Frame Start
    │
    ▼
Read Inputs (throttle, env)
    │
    ▼
Calculate Spool Speed
    ├─ N1 = f(throttle, current_N1, acceleration_rate)
    ├─ N2 = f(throttle, current_N2, acceleration_rate)
    └─ Handle ramp limits
    │
    ▼
Calculate Temperatures
    ├─ Compressor outlet
    ├─ Combustor exit
    ├─ Turbine inlet/outlet
    └─ Exhaust temperature
    │
    ▼
Calculate Pressures
    ├─ Each stage
    ├─ Pressure ratios
    └─ Flow characteristics
    │
    ▼
Calculate Other Parameters
    ├─ Fuel flow
    ├─ Airflow mass
    ├─ Thrust estimate
    └─ Efficiency
    │
    ▼
Apply Constraints
    ├─ Speed limits
    ├─ Temperature limits
    ├─ Pressure limits
    └─ Safety margins
    │
    ▼
Update Component Positions
    ├─ Blade rotations
    ├─ Particle positions
    └─ Emission rates
    │
    ▼
Store Telemetry
    │
    ▼
Frame End
```

### 8.2 Engine State Machine

```
State: IDLE
├─ N1: 0%
├─ N2: 0%
└─ Throttle: 0%
    │
    └─ throttle_increase → START
           │
           ▼
    State: STARTING
    ├─ N1: ramping 0→idle
    ├─ N2: ramping 0→idle
    └─ Sequence: 5s
        │
        └─ reaches_idle → RUNNING
               │
               ▼
        State: RUNNING
        ├─ N1: controlled by throttle
        ├─ N2: controlled by throttle
        ├─ Fuel flow: active
        └─ All systems: active
            │
            └─ throttle_to_zero → SHUTDOWN
                   │
                   ▼
            State: SHUTDOWN
            ├─ N1: ramping idle→0
            ├─ N2: ramping idle→0
            └─ Sequence: 10s
                │
                └─ reaches_zero → IDLE
```

---

## 9. UI/UX ARCHITECTURE

### 9.1 Component Hierarchy

```
App Container (white bg)
├─ Top Navigation Bar (glass)
│  ├─ Logo/title
│  ├─ Mode selector
│  └─ View controls
├─ Main Layout (flex)
│  ├─ Left Sidebar (collapsible)
│  │  ├─ Component tree
│  │  ├─ Preset buttons
│  │  └─ View options
│  ├─ Canvas Container (center)
│  │  └─ Three.js canvas
│  └─ Right Properties (collapsible)
│     ├─ Component info
│     ├─ Parameter display
│     └─ Material properties
└─ Bottom Telemetry (collapsible)
   ├─ Gauge cluster
   ├─ Parameter list
   └─ History graph
```

### 9.2 Responsive Breakpoints

```
Mobile (< 600px)
├─ Stack all panels vertically
├─ Bottom nav instead of sidebar
├─ Hide secondary info
└─ Touch-optimized targets (44px+)

Tablet (600px - 1024px)
├─ Collapsible left sidebar
├─ Bottom telemetry drawer
├─ Adaptive canvas size
└─ Touch and stylus support

Desktop (> 1024px)
├─ Persistent sidebars
├─ Full telemetry display
├─ Keyboard shortcuts
└─ Cursor-optimized UI
```

---

## 10. PERFORMANCE TARGETS

### 10.1 Frame Budget (16.67ms @ 60fps)

```
Frame (16.67ms)
├─ Input handling: 1ms
├─ Simulation: 3ms
├─ Update scene: 2ms
├─ Render (Three.js): 8ms
├─ Post-processing: 1ms
└─ UI update: 1.67ms
```

### 10.2 Memory Budget

```
Total: ~150MB on target device

Breakdown:
├─ Three.js objects: 40MB
├─ Textures: 30MB
├─ Buffers/geometry: 35MB
├─ JavaScript runtime: 25MB
├─ UI elements: 15MB
└─ Overhead/misc: 10MB
```

### 10.3 Network Performance

```
Initial Load:
├─ HTML/CSS/JS: 200KB (gzipped)
├─ Textures: 400KB
├─ Audio: 100KB
└─ Total: ~700KB
├─ Target load time: <3s on 10Mbps

Bandwidth:
├─ Typical session: 5-10MB
├─ Per-session duration: 10-60 minutes
└─ CDN caching: All static assets
```

---

## 11. SCALABILITY & EXTENSIBILITY

### 11.1 Adding New Components
```javascript
// Simple pattern for new engine component
const newComponent = GeometryFactory.create({
  type: 'custom-component',
  geometry: {...},
  material: {...},
  position: {...}
});
engineGroup.add(newComponent);
```

### 11.2 Adding New Visualization Modes
```javascript
// Extension point for new modes
ViewModeManager.register({
  name: 'thermal-analysis',
  shader: customShader,
  setup: (scene) => {...},
  update: (state) => {...}
});
```

### 11.3 Adding New Simulation Parameters
```javascript
// FADEC parameter extension
SimulationEngine.addParameter({
  name: 'custom-param',
  min: 0,
  max: 100,
  update: (throttle) => {...}
});
```

---

## 12. TESTING ARCHITECTURE

### 12.1 Test Categories

**Unit Tests**
- Individual functions (geometry generation, calculations)
- Input normalization
- State updates
- Material creation

**Integration Tests**
- Module communication
- Event propagation
- State consistency
- Data flow

**Performance Tests**
- Frame timing
- Memory profiling
- GPU utilization
- Load time measurement

**Visual Tests**
- Screenshot comparison
- Rendering correctness
- UI layout (responsive)
- Animation smoothness

### 12.2 Quality Gates
- All unit tests pass
- No console errors
- 60fps on desktop
- 45fps on mobile
- Memory usage <150MB

---

## 13. DEPLOYMENT ARCHITECTURE

### 13.1 Build Output
```
AATISH-Boeing-Aeroengine-Explorer/
├── index.html              (production bundle)
├── README.md
└── assets/
    └── (external resources)
```

### 13.2 CDN Strategy
- Static assets on CDN with cache headers
- HTML index with cache busting
- Gzip compression for text
- WebP images with PNG fallback

### 13.3 Browser Compatibility
- Chrome 90+ (primary)
- Firefox 88+
- Safari 14+
- Edge 90+
- Graceful degradation for unsupported features

---

## 14. DOCUMENTATION ARCHITECTURE

### 14.1 Documentation Hierarchy
```
README.md (Quick start)
├─ PROJECT_SPEC.md (Requirements)
├─ ARCHITECTURE.md (This document)
├─ DESIGN_SYSTEM.md (UI/UX specs)
├─ MODULES.md (Technical details)
├─ ROADMAP.md (Timeline)
└─ TASKS.md (Implementation)
```

### 14.2 Code Documentation
- Inline comments for complex logic
- JSDoc for functions/classes
- Usage examples in README
- Troubleshooting guide

---

**End of Architecture Document**

*Maintained by Software Architecture team. Updated when architecture changes require.*

---

More projects are in development. Updates will be shared in the repository READMEs as new work is ready.
