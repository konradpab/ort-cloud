# ORT Cloud Architecture Documentation

## System Overview

The ORT Cloud is a client-side interactive visualization system built on vanilla JavaScript with HTML5 Canvas rendering. It implements a multi-layer ontological graph with physics-based layout and real-time interaction.

## Core Components

### 1. Data Layer

#### Node Schema
```javascript
{
  id: String,              // Unique identifier (e.g., "emotion:joy")
  type: String,            // Node type (emotion, value, cognitive_frame, etc.)
  layer: String,           // Layer membership (emotions, values, cognition, etc.)
  label: Object,           // Multilingual labels { en, pl, es, fr, de, el }
  coordinates: Object,     // VAD space { valence, arousal, dominance }
  systemLevel: String,     // Complexity level (individual → universal)
  family: String,          // Linguistic family (germanic, slavic, romance, hellenic)
  color: String,           // Visual identifier (hex color)
  x: Number,               // Canvas x position
  y: Number,               // Canvas y position
  vx: Number,              // Velocity x
  vy: Number               // Velocity y
}
```

#### Edge Schema
```javascript
{
  source: String,          // Source node ID
  target: String,          // Target node ID
  weight: Number,          // Relationship strength (0.0-1.0)
  type: String,            // Relationship type
  bidirectional: Boolean,  // Is relationship symmetric?
  note: String             // Optional annotation
}
```

#### Relationship Types

| Type | Description | Visual | Directionality |
|------|-------------|--------|----------------|
| `opposite` | Polar opposition | Dashed blue | Bidirectional |
| `supports` | Reinforcement | Solid green | Directional |
| `conflicts` | Tension | Dashed red | Bidirectional |
| `enables` | Cognitive enablement | Solid green | Directional |
| `shapes` | Formation influence | Solid green | Directional |
| `contextualizes` | System framing | Solid gray | Directional |
| `culturally_colors` | Linguistic nuance | Solid cyan | Directional |

### 2. Rendering Engine

#### Canvas Architecture
```
┌─────────────────────────────────────┐
│         Canvas Context              │
│  ┌───────────────────────────────┐  │
│  │   Camera Transform Layer      │  │
│  │  • Translation (pan)          │  │
│  │  • Scale (zoom)               │  │
│  │  • Offset management          │  │
│  │                               │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │   Edge Rendering        │  │  │
│  │  │  • Line drawing         │  │  │
│  │  │  • Color mapping        │  │  │
│  │  │  • Dash patterns        │  │  │
│  │  └─────────────────────────┘  │  │
│  │                               │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │   Node Rendering        │  │  │
│  │  │  • Circle geometry      │  │  │
│  │  │  • Size by centrality   │  │  │
│  │  │  • Label overlay        │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

#### Rendering Pipeline
1. **Clear Canvas**: Reset entire canvas
2. **Apply Camera Transform**: Scale + translate
3. **Render Edges**: Filter by active layers, apply styling
4. **Render Nodes**: Size by centrality, color by type
5. **Render Labels**: Conditional on zoom level and selection
6. **Restore Context**: Reset transform

### 3. Physics Simulation

#### Force Model
The system implements a modified Fruchterman-Reingold force-directed algorithm:

**Attraction Force** (Connected Nodes)
```javascript
F_attraction = k_a × (d - d_ideal) × w
where:
  k_a = 0.01 (attraction constant)
  d = current distance between nodes
  d_ideal = 100 (ideal edge length)
  w = edge weight (0.0-1.0)
```

**Repulsion Force** (All Node Pairs)
```javascript
F_repulsion = k_r / d²
where:
  k_r = 3000 (repulsion constant)
  d = distance between nodes
  Applied only when d < 200 (cutoff distance)
```

**Center Gravity**
```javascript
F_gravity = (center - position) × k_g
where:
  k_g = 0.001 (gravity constant)
  Pulls all nodes toward canvas center
```

**Velocity Update**
```javascript
velocity = velocity × damping + force
position = position + velocity
where:
  damping = 0.9 (energy dissipation)
```

#### Simulation Loop
```javascript
function animate() {
  applyForces()      // Calculate and apply all forces
  render()           // Draw current state
  requestAnimationFrame(animate)
}
```

### 4. Interaction System

#### Event Handling

**Mouse Down**
- Check if click is on node → Start drag
- Otherwise → Start pan

**Mouse Move**
- If dragging node → Update node position, zero velocity
- If panning → Update camera offset
- Otherwise → Check hover, update tooltip

**Mouse Up**
- If was dragging node → Select node, show info panel
- Reset drag state

**Mouse Wheel**
- Adjust camera zoom (0.3x - 3.0x)
- Constrained to prevent over-zoom

#### Coordinate Transformation
```javascript
function getMousePos(e) {
  const rect = canvas.getBoundingClientRect()
  return {
    x: (clientX - rect.left - width/2) / zoom + width/2 - offset.x,
    y: (clientY - rect.top - height/2) / zoom + height/2 - offset.y
  }
}
```

### 5. Layer Management

#### Layer Structure
```
emotions     → 8 nodes (primary emotions)
values       → 10 nodes (Schwartz values)
cognition    → 12 nodes (cognitive frameworks)
systems      → 7 nodes (scale levels)
linguistic   → 4 nodes (language families)
cultural     → 15 nodes (optional, display rules)
dyads        → 8 nodes (optional, compound emotions)
```

#### Toggle Mechanism
```javascript
activeLayers = Set(['emotions', 'values', 'cognition', ...])

// Filtering in render
if (!activeLayers.has(node.layer)) return  // Skip node
if (!activeLayers.has(source.layer) || 
    !activeLayers.has(target.layer)) return  // Skip edge
```

### 6. State Management

#### Global State
```javascript
const state = {
  // Data
  allNodes: Object,           // { nodeId: nodeObject }
  allEdges: Array,            // [edge, edge, ...]
  
  // View
  currentLanguage: String,    // 'en', 'pl', 'es', etc.
  activeLayers: Set,          // Set of active layer names
  
  // Selection
  selectedNode: Node|null,    // Currently selected node
  hoveredNode: Node|null,     // Currently hovered node
  
  // Interaction
  isDragging: Boolean,        // Is camera panning?
  dragNode: Node|null,        // Currently dragged node
  
  // Camera
  cameraOffset: {x, y},       // Pan offset
  cameraZoom: Number,         // Zoom level (0.3-3.0)
  lastMousePos: {x, y}        // Previous mouse position
}
```

## Performance Optimization

### Current Optimizations

1. **Selective Rendering**
   - Only render nodes/edges in active layers
   - Skip labels when zoomed out

2. **Physics Cutoff**
   - Repulsion only calculated for nodes < 200px apart
   - Reduces O(n²) complexity impact

3. **Canvas Optimization**
   - Single canvas context (no layer stacking)
   - Batch drawing operations

### Potential Optimizations

1. **Spatial Indexing**
   - Quadtree for collision detection
   - Reduces hover/click detection from O(n) to O(log n)

2. **Web Workers**
   - Move physics simulation to worker thread
   - Main thread only for rendering

3. **Level of Detail**
   - Simplified rendering at low zoom
   - Progressive label display

4. **WebGL Rendering**
   - GPU-accelerated edge drawing
   - Instance rendering for thousands of nodes

## Data Flow

```
User Input
    ↓
Event Handler
    ↓
State Update ────→ Info Panel Update
    ↓                      ↓
Physics Sim          UI Render
    ↓
Canvas Render
    ↓
Display
```

## Extension Points

### Adding New Node Types

1. Define schema in `ortData`:
```javascript
ortData.newLayer = {
  newNode: {
    id: "newLayer:newNode",
    type: "new_type",
    layer: "newLayer",
    // ... standard fields
  }
}
```

2. Add to layer controls HTML
3. Define relationship types involving new nodes

### Adding New Relationship Types

1. Add relationship type to schema
2. Define visual style in render function
3. Add to legend
4. Include in edge filtering logic

### Adding New Layouts

Implement layout function:
```javascript
function myCustomLayout(nodes) {
  nodes.forEach((node, i) => {
    // Calculate x, y positions
    node.x = /* custom positioning */
    node.y = /* custom positioning */
  })
}
```

Hook into layout selector:
```javascript
if (layoutMode === 'myCustom') {
  myCustomLayout(Object.values(allNodes))
}
```

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Rendering | HTML5 Canvas | High performance, full control |
| Physics | Custom implementation | Lightweight, no dependencies |
| Interaction | Vanilla JS | No framework overhead |
| Styling | CSS3 | Modern visual effects |
| Data Format | JSON | Portable, editable |

## Browser Compatibility

| Browser | Min Version | Notes |
|---------|-------------|-------|
| Chrome | 90+ | Recommended |
| Firefox | 88+ | Full support |
| Safari | 14+ | Canvas performance varies |
| Edge | 90+ | Full support |
| Mobile Safari | 14+ | Touch events supported |
| Mobile Chrome | 90+ | Touch events supported |

## Future Architecture Considerations

### Backend Integration
```
Client (Canvas App)
    ↓ GraphQL/REST
Server (Node.js/Python)
    ↓ ORM
Database (Neo4j/PostgreSQL)
```

### Real-Time Collaboration
```
Client A ─┐
          ├→ WebSocket Server → Broadcast
Client B ─┘
```

### Machine Learning Integration
```
Ontology Data → Embedding Model → Vector DB
                     ↓
            Similarity Queries
                     ↓
         Semantic Distance Edges
```

## Security Considerations

### Current (Client-Only)
- No server = no attack surface
- XSS risk only through user customization
- Safe data storage in local variables

### Future (With Backend)
- Input validation for user-submitted nodes
- Rate limiting on API
- Authentication for collaborative editing
- CORS configuration
- SQL/NoSQL injection prevention

## Monitoring & Debugging

### Performance Metrics
```javascript
// FPS counter
let lastTime = performance.now()
function measureFPS() {
  const now = performance.now()
  const fps = 1000 / (now - lastTime)
  console.log(`FPS: ${fps.toFixed(1)}`)
  lastTime = now
}
```

### Debug Mode
```javascript
const DEBUG = true

if (DEBUG) {
  // Show node IDs
  // Draw force vectors
  // Log physics calculations
}
```

## Deployment Architecture

### Static Hosting (Current)
```
CDN (Cloudflare/Netlify)
    ↓
Static HTML/JS/CSS
```

### With Backend (Future)
```
Load Balancer
    ├→ App Server 1 (API)
    ├→ App Server 2 (API)
    └→ Static Assets (CDN)
           ↓
        Database Cluster
```

---

**Version**: 1.0.0  
**Last Updated**: 2025-02-16  
**Maintainer**: [Your Name]
