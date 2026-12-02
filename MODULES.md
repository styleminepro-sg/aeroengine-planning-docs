# Aeroengine Explorer

> **Document status:** Planning draft. Listed features, measurements, and targets are proposals unless confirmed in the working application. This is an independent educational project and is not affiliated with Boeing or another aerospace company.

## Module Specifications & Technical Details

**Version:** 1.0  
**Date:** August 2026  

---

## 1. MODULE OVERVIEW

The application is structured as a collection of interconnected modules, each with clear responsibilities and well-defined interfaces. All modules are implemented within a single `index.html` file using ES6 module syntax.

### 1.1 Module Dependency Graph

```
Application Core (index.html)
│
├─ HTMLFramework
│  └─ DOM initialization, event listeners
│
├─ CSSTheme
│  └─ Style variables, responsive design
│
├─ InitializationModule
│  ├─ Three.js setup
│  ├─ WebGL renderer creation
│  ├─ Scene initialization
│  └─ Event wiring
│
├─ EngineGeometryModule
│  ├─ Component factories
│  ├─ Geometry generation
│  ├─ Material creation
│  └─ Mesh assembly
│
├─ SimulationModule
│  ├─ FADEC controller
│  ├─ Parameter calculation
│  ├─ State machine
│  └─ Animation update
│
├─ CameraModule
│  ├─ Orbit control
│  ├─ Pan control
│  ├─ Zoom control
│  ├─ Preset storage
│  └─ Animation flights
│
├─ InputManagerModule
│  ├─ Mouse handlers
│  ├─ Touch handlers
│  ├─ Keyboard handlers
│  ├─ Gesture recognition
│  └─ Event normalization
│
├─ ViewModeModule
│  ├─ Mode registry
│  ├─ Mode switching
│  ├─ Shader selection
│  └─ Visualization control
│
├─ UIControllerModule
│  ├─ Panel rendering
│  ├─ Button handlers
│  ├─ Panel state
│  └─ Adaptive layout
│
├─ SelectionManagerModule
│  ├─ Component selection
│  ├─ Highlight management
│  ├─ Information display
│  └─ Multi-selection
│
├─ TelemetryModule
│  ├─ Data collection
│  ├─ History storage
│  ├─ Real-time display
│  └─ Graph rendering
│
├─ ParticleSystemModule
│  ├─ Particle emitters
│  ├─ Airflow visualization
│  ├─ Exhaust simulation
│  └─ Flame effects
│
├─ AnimationLoopModule
│  ├─ Frame timing
│  ├─ RequestAnimationFrame
│  ├─ Subsystem coordination
│  └─ Performance monitoring
│
└─ BootSequenceModule
   ├─ Startup screen
   ├─ Loading animation
   ├─ System initialization feedback
   └─ Transition to main app
```

---

## 2. MODULE SPECIFICATIONS

### 2.1 HTMLFramework Module

**Responsibility**
- Structure the DOM with all UI containers
- Create root elements for each panel/section
- Establish initial visibility states
- Wire up event listeners

**Export API**
```javascript
export const HTMLFramework = {
  // DOM references
  domElements: {
    canvas: HTMLCanvasElement,
    navBar: HTMLElement,
    leftSidebar: HTMLElement,
    rightProperties: HTMLElement,
    bottomTelemetry: HTMLElement,
    // ... other elements
  },
  
  // Methods
  initialize: () => void,
  togglePanel: (panelName: string) => void,
  updatePanelContent: (panelName: string, content: HTMLElement) => void
};
```

**Key Elements**
```html
<div id="app">
  <nav id="nav-bar" class="glass-panel"></nav>
  <div id="main-layout">
    <aside id="left-sidebar"></aside>
    <div id="canvas-container">
      <canvas id="three-canvas"></canvas>
    </div>
    <aside id="right-properties"></aside>
  </div>
  <div id="bottom-telemetry"></div>
</div>
```

### 2.2 CSSTheme Module

**Responsibility**
- Define and manage all design tokens
- Apply theme variables to root CSS
- Handle responsive breakpoints
- Support theme switching (future)

**Export API**
```javascript
export const CSSTheme = {
  tokens: {
    colors: {...},
    spacing: {...},
    typography: {...},
    shadows: {...},
    durations: {...}
  },
  
  breakpoints: {
    mobile: 600,
    tablet: 1024,
    desktop: 1440
  },
  
  applyTheme: (tokens: object) => void,
  getToken: (path: string) => string
};
```

**Token Categories**
- Colors (background, text, accent, semantic)
- Spacing (scale: xs, sm, md, lg, xl, 2xl, 3xl, 4xl)
- Typography (sizes, weights, families)
- Shadows (elevation levels)
- Animation (durations, easing functions)
- Border radius (sm, md, lg)

### 2.3 InitializationModule

**Responsibility**
- Set up Three.js scene, camera, renderer
- Configure WebGL context
- Initialize lighting system
- Create render target and effects composer
- Bind event listeners

**Export API**
```javascript
export const InitializationModule = {
  initialize: async () => Promise<InitializationResult>,
  
  scene: THREE.Scene,
  camera: THREE.PerspectiveCamera,
  renderer: THREE.WebGLRenderer,
  composer: EffectComposer
};

interface InitializationResult {
  success: boolean,
  fps: number,
  capabilities: GPUCapabilities
}
```

**Initialization Steps**
1. Create WebGL renderer
2. Configure pixel ratio and AA
3. Create scene and lighting
4. Create camera with aspect ratio
5. Create effect composer
6. Add post-processing passes
7. Set up render loop hook
8. Handle window resize

### 2.4 EngineGeometryModule

**Responsibility**
- Generate 3D geometry for all engine components
- Create and apply materials
- Assemble components into groups
- Generate selection map
- Support LOD switching

**Export API**
```javascript
export const EngineGeometryModule = {
  createEngine: (options: EngineOptions) => EngineAssembly,
  createComponent: (type: string, spec: ComponentSpec) => THREE.Mesh,
  getMaterial: (type: string) => THREE.Material,
  getSelectionMap: () => Map<ComponentID, THREE.Mesh>,
  updateLOD: (level: LODLevel) => void
};

interface EngineAssembly {
  group: THREE.Group,
  components: Map<string, THREE.Object3D>,
  selectionMap: Map<ComponentID, THREE.Mesh>,
  materials: Map<string, THREE.Material>
}
```

**Component Types**
- Intake (cone geometry)
- Fan (hub + blade array)
- Compressor (multi-stage blade rows)
- Combustor (cylindrical chamber)
- Turbine (high/low pressure stages)
- Exhaust (nozzle geometry)
- Shaft (axial cylinder with detail)

**Material Types**
- PBR Metallic (blades, shaft)
- Ceramic (turbine coatings)
- Matte (combustor)
- Glass (intake cowl)
- Blueprint Wireframe (grid overlay)

### 2.5 SimulationModule

**Responsibility**
- Implement FADEC control logic
- Calculate engine parameters each frame
- Manage engine state machine
- Update component rotations
- Generate telemetry data

**Export API**
```javascript
export const SimulationModule = {
  // Input
  setThrottle: (value: number) => void,
  setEnvironment: (temp: number, pressure: number) => void,
  
  // State
  state: EngineState,
  parameters: EngineParameters,
  
  // Methods
  update: (dt: number) => void,
  startup: () => void,
  shutdown: () => void,
  reset: () => void,
  
  // Getters
  getN1: () => number,
  getN2: () => number,
  getStatus: () => EngineStatus,
  getTelemetry: () => TelemetryData
};

interface EngineParameters {
  n1: number,              // 0-100%
  n2: number,              // 0-100%
  fuelFlow: number,        // kg/s
  turbineInlet: number,    // °C
  turbineOutlet: number,   // °C
  pressureRatio: number,   // total/static
  efficiency: number,      // %
  thrust: number           // kN
}
```

**Engine States**
- `IDLE`: Engine at rest, N1/N2 = 0%
- `STARTING`: Spool-up sequence, 0→idle (5s)
- `RUNNING`: Normal operation, idle→max
- `SHUTDOWN`: Spool-down sequence, max→0 (10s)

**FADEC Logic**
```
Input: throttle (0-1), current N1/N2
├─ Calculate target speeds based on throttle
├─ Apply spool rate limits (acceleration)
├─ Apply safety constraints
├─ Calculate compressor outlet temp
├─ Calculate turbine temperatures
├─ Calculate pressures
├─ Update fuel flow
└─ Return parameters
```

### 2.6 CameraModule

**Responsibility**
- Handle camera orbit, pan, zoom
- Smooth camera animations
- Manage preset views
- Calculate target focus points
- Handle auto-rotate

**Export API**
```javascript
export const CameraModule = {
  // Control modes
  orbitControl: (dx: number, dy: number) => void,
  panControl: (dx: number, dy: number) => void,
  zoomControl: (delta: number) => void,
  
  // Preset management
  goToPreset: (preset: string, duration: number) => void,
  savePreset: (name: string) => void,
  loadPreset: (name: string) => void,
  
  // Focus control
  focusComponent: (componentId: string, duration: number) => void,
  reset: () => void,
  
  // Auto-rotate
  toggleAutoRotate: (enabled: boolean) => void,
  
  // State
  camera: THREE.Camera,
  presets: Map<string, CameraPreset>
};

interface CameraPreset {
  position: [number, number, number],
  target: [number, number, number],
  fov: number
}
```

**Interaction Behaviors**
- Orbit: Right-click + drag → rotate around center
- Pan: Middle-click + drag → translate view
- Zoom: Scroll wheel → magnification (1x-10x)
- Focus: Click component → auto-target with smooth animation
- Reset: Double-click → return to default view

### 2.7 InputManagerModule

**Responsibility**
- Capture and normalize all input events
- Recognize touch gestures
- Handle keyboard shortcuts
- Emit standardized input commands
- Support mobile vs desktop

**Export API**
```javascript
export const InputManagerModule = {
  // Input state
  mouse: MouseState,
  touch: TouchState,
  keyboard: KeyboardState,
  
  // Event binding
  initialize: () => void,
  
  // Command emission
  onCommand: (callback: CommandHandler) => void,
  onGesture: (callback: GestureHandler) => void,
  
  // State queries
  isMouseDown: (button: number) => boolean,
  isTouchActive: () => boolean,
  isKeyPressed: (key: string) => boolean
};

interface InputCommand {
  type: 'camera.rotate' | 'camera.pan' | 'camera.zoom' | 'select' | ...,
  data: object
}

interface GestureEvent {
  type: 'pinch' | 'rotate' | 'swipe' | 'longpress' | 'doubletap',
  scale?: number,
  angle?: number,
  direction?: string
}
```

**Gesture Recognition**
- Single touch → camera rotation
- Double tap → zoom to component
- Two-finger pinch → zoom magnification
- Two-finger rotate → orbital rotation
- Long press → context menu
- Swipe → panel navigation (mobile)

### 2.8 ViewModeModule

**Responsibility**
- Manage visualization modes
- Switch shaders and materials
- Update component visibility
- Handle mode-specific effects
- Cache mode configurations

**Export API**
```javascript
export const ViewModeModule = {
  // Mode management
  modes: Map<ModeName, ViewMode>,
  currentMode: ModeName,
  
  // Control
  switchMode: (mode: ModeName, duration: number) => void,
  
  // Registration
  registerMode: (spec: ViewModeSpec) => void,
  
  // State
  getModeConfig: (mode: ModeName) => ViewModeConfig
};

interface ViewMode {
  name: string,
  shader?: string,
  materials?: MaterialOverride[],
  visibility?: VisibilityRule[],
  effects?: EffectConfig[]
}
```

**Supported Modes**
1. **Normal**: Default rendering with PBR materials
2. **Exploded**: Components separated along axes
3. **Wireframe**: Edge-only rendering
4. **X-Ray**: Transparent materials, internal visibility
5. **Section Cut**: Cross-section plane
6. **Blueprint**: Grid overlay + schematic lines
7. **Heat Map**: Temperature-based coloring
8. **Airflow**: Particle system visualization
9. **Component Isolation**: Single component, others hidden
10. **Inspection**: Measurements and callouts visible

### 2.9 UIControllerModule

**Responsibility**
- Render and update UI panels
- Handle button clicks and form inputs
- Manage panel collapse/expand
- Update adaptive layout
- Display component information

**Export API**
```javascript
export const UIControllerModule = {
  // Panel control
  togglePanel: (panel: PanelName) => void,
  showPanel: (panel: PanelName) => void,
  hidePanel: (panel: PanelName) => void,
  
  // Content updates
  updateProperties: (data: ComponentInfo) => void,
  updateTelemetry: (data: TelemetryData) => void,
  updateComponentList: (components: Component[]) => void,
  
  // State queries
  isPanelOpen: (panel: PanelName) => boolean,
  getLayout: () => LayoutState,
  
  // Event binding
  onButtonClick: (buttonId: string, callback: Function) => void,
  onSliderChange: (sliderId: string, callback: Function) => void
};
```

**Panels**
- **Navigation Bar**: Controls, mode selector, help
- **Left Sidebar**: Component tree, view presets, settings
- **Right Properties**: Selected component info, parameters
- **Bottom Telemetry**: Real-time gauges, graphs, telemetry data

### 2.10 SelectionManagerModule

**Responsibility**
- Track selected component
- Update visual highlighting
- Display component properties
- Handle multi-selection
- Manage selection state

**Export API**
```javascript
export const SelectionManagerModule = {
  // Selection control
  selectComponent: (componentId: string) => void,
  deselectComponent: () => void,
  toggleComponent: (componentId: string) => void,
  clearSelection: () => void,
  
  // State
  selectedComponent: ComponentID | null,
  isSelected: (componentId: ComponentID) => boolean,
  
  // Events
  onSelectionChange: (callback: SelectionHandler) => void,
  
  // Information
  getComponentInfo: (componentId: ComponentID) => ComponentInfo
};

interface ComponentInfo {
  id: string,
  name: string,
  type: string,
  material: string,
  temperature?: number,
  pressure?: number,
  rotation?: Quaternion,
  position?: Vector3
}
```

**Selection Visual Feedback**
- Highlight: 10% bright tint + outline
- Outline: 2px engine-orange stroke
- Properties: Display in right panel
- Animation: 200ms ease transition

### 2.11 TelemetryModule

**Responsibility**
- Collect real-time engine parameters
- Maintain history buffer
- Compute statistics (min/max/avg)
- Format for display
- Log significant events

**Export API**
```javascript
export const TelemetryModule = {
  // Data collection
  recordData: (data: TelemetryFrame) => void,
  
  // Data retrieval
  getCurrentData: () => TelemetryData,
  getHistoryData: (window: number) => TelemetryFrame[],
  getStatistics: (parameter: string) => Statistics,
  
  // Event logging
  logEvent: (event: TelemetryEvent) => void,
  getEventLog: () => TelemetryEvent[],
  
  // Export
  exportData: (format: 'csv' | 'json') => string
};

interface TelemetryFrame {
  timestamp: number,
  n1: number,
  n2: number,
  fuelFlow: number,
  turbineInlet: number,
  turbineOutlet: number,
  pressureRatio: number,
  efficiency: number,
  thrust: number
}
```

**Data Storage**
- Real-time buffer: Last 60 seconds (60 frames)
- Aggregation: 1-second blocks for history
- Maximum retention: 1 hour of data
- Statistical window: sliding 30-second window

### 2.12 ParticleSystemModule

**Responsibility**
- Create and manage particle emitters
- Update particles each frame
- Render particle systems
- Synchronize with simulation
- Handle LOD transitions

**Export API**
```javascript
export const ParticleSystemModule = {
  // Emitter control
  createEmitter: (spec: EmitterSpec) => Emitter,
  removeEmitter: (id: string) => void,
  
  // Animation
  update: (dt: number, engineState: EngineState) => void,
  setEmissionRate: (emitterId: string, rate: number) => void,
  
  // Scene integration
  mesh: THREE.Points,
  initialize: (scene: Scene) => void
};

interface EmitterSpec {
  position: Vector3,
  velocity: Vector3,
  rate: number,           // particles/sec
  lifetime: number,       // seconds
  size: number,           // pixels
  color: Color,
  acceleration?: Vector3
}
```

**Emitter Types**
- Intake airflow (blue particles, forward)
- Combustor flame (red/orange particles, upward)
- Exhaust plume (gray particles, backward+down)
- Heat shimmer (transparent, rising effect)

### 2.13 AnimationLoopModule

**Responsibility**
- Request animation frames
- Coordinate all subsystems
- Measure frame timing
- Throttle updates if needed
- Handle performance monitoring

**Export API**
```javascript
export const AnimationLoopModule = {
  // Lifecycle
  start: () => void,
  stop: () => void,
  pause: () => void,
  resume: () => void,
  
  // Subscriptions
  onFrameStart: (callback: FrameCallback) => void,
  onFrameEnd: (callback: FrameCallback) => void,
  onFrameError: (callback: ErrorCallback) => void,
  
  // State
  frameCount: number,
  deltaTime: number,
  fps: number,
  targetFps: number
};

interface FrameData {
  frameCount: number,
  deltaTime: number,
  timestamp: number,
  fps: number
}
```

**Frame Cycle**
```
requestAnimationFrame()
  ├─ onFrameStart callbacks
  ├─ InputManager.process()
  ├─ SimulationModule.update(dt)
  ├─ CameraModule.update(dt)
  ├─ ParticleSystemModule.update(dt)
  ├─ SelectionManager.updateHighlights()
  ├─ Renderer.render()
  ├─ onFrameEnd callbacks
  └─ repeat
```

### 2.14 BootSequenceModule

**Responsibility**
- Display startup screen
- Manage loading state
- Show initialization progress
- Transition to main application
- Handle boot events

**Export API**
```javascript
export const BootSequenceModule = {
  // Lifecycle
  initialize: () => Promise<void>,
  startLoadingScreen: () => void,
  updateProgress: (percent: number, message: string) => void,
  completeLoading: () => Promise<void>,
  
  // State
  isComplete: boolean,
  progress: number,
  currentMessage: string,
  
  // Events
  onComplete: (callback: Function) => void
};
```

**Boot Stages**
1. Entry screen (Initiate System button)
2. Loading screen (0-100% progress)
3. Initialization messages (real progress tracking)
4. Ready state (All Systems Operational)
5. Transition to main app

---

## 3. MODULE COMMUNICATION PATTERNS

### 3.1 Event-Driven Communication

**Publisher-Subscriber Pattern**
```javascript
// Subscribe
ApplicationState.on('engineStart', (data) => {
  CameraModule.focusComponent('fan', 1000);
});

// Publish
ApplicationState.emit('engineStart', { timestamp, n1, n2 });
```

### 3.2 Dependency Injection

**Module Initialization**
```javascript
const app = {
  initialize() {
    HTMLFramework.initialize();
    CSSTheme.applyTheme();
    
    return InitializationModule.initialize().then(() => {
      const engine = EngineGeometryModule.createEngine();
      InitializationModule.scene.add(engine.group);
      
      AnimationLoopModule.start();
    });
  }
};
```

### 3.3 State Consistency

**Immutable State Updates**
```javascript
// Bad: mutable update
engineState.n1 = 50;

// Good: immutable update
const newState = {
  ...engineState,
  n1: 50
};

// Notify observers
ApplicationState.notify('parametersChanged', newState);
```

---

## 4. MODULE INTEGRATION POINTS

### 4.1 User Input Flow
```
Input Event
  → InputManager.process()
  → Normalized Command
  → CameraModule | UIController | SimulationModule
  → State Update
  → AnimationLoop renders
  → User sees result
```

### 4.2 Simulation Update Flow
```
Animation Frame
  → SimulationModule.update(dt)
  → Calculate parameters
  → TelemetryModule.record()
  → Update component rotations
  → ParticleSystemModule.update()
  → Renderer.render()
```

### 4.3 Component Selection Flow
```
User clicks component
  → InputManager detects click
  → Raycast selection
  → SelectionManager.selectComponent()
  → Highlight applied
  → Properties updated
  → UIController displays info
```

---

## 5. ERROR HANDLING

### 5.1 Module Error Strategies

**Initialization Errors**
```javascript
try {
  await InitializationModule.initialize();
} catch (error) {
  UIController.showError('WebGL not supported');
  return; // Graceful degradation
}
```

**Runtime Errors**
```javascript
AnimationLoopModule.onFrameError((error) => {
  console.error('Frame error:', error);
  // Log to telemetry
  // Continue running (non-critical)
});
```

### 5.2 Recovery Strategies
- Automatic scene recovery on WebGL loss
- Parameter bounds enforcement
- Graceful LOD reduction
- Error logging with context
- User notification for critical errors

---

## 6. TESTING STRATEGIES

### 6.1 Unit Testing
- Test individual calculation functions
- Mock dependencies
- Verify state updates
- Test edge cases

### 6.2 Integration Testing
- Test module communication
- Verify event propagation
- Test state consistency
- Validate data flows

### 6.3 Performance Testing
- Frame rate measurement
- Memory profiling
- GPU utilization tracking
- Load time analysis

---

**End of Module Specifications**

*Maintained by development team. Updated as modules evolve.*

---

More projects are in development. Updates will be shared in the repository READMEs as new work is ready.
