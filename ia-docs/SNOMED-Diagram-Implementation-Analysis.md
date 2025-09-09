# SNOMED CT Diagram Implementation Analysis & Modernization Guide
## Legacy Analysis and React Migration Strategy

**Version:** 1.0  
**Date:** September 2025  
**Focus:** Diagram Panel Implementation and Interactive Enhancements

## Executive Summary

This document analyzes the current SNOMED CT diagram implementation in the legacy jQuery-based system and provides comprehensive recommendations for modernizing it as a React component. The current implementation creates SVG-based concept definition diagrams following SNOMED International's diagramming specification but faces scalability and interactivity limitations that can be addressed through modern web technologies.

## Legacy Implementation Analysis

### Current Architecture (`js/drawConceptDiagram.js` & `js/svgdiagrammingv2.js`)

#### Core Drawing Function
```javascript
function drawConceptDiagram(concept, div, options) {
    // Parses concept relationships into IS-A and attribute models
    var svgIsaModel = [];    // Parent relationships (116680003)
    var svgAttrModel = [];   // All other relationships
    
    // Creates fixed-size SVG canvas (1000x2000px)
    parentDiv.svg({ settings: { width: '1000px', height: '2000px' }});
    
    // Builds diagram through recursive expression drawing
    y = drawExpression(svg, x, y, circle1);
}
```

#### Visual Element Creation
```javascript
function drawSctBox(svg, x, y, label, sctid, cssClass) {
    // Creates concept boxes with different styling based on type:
    // - sct-primitive-concept: #99ccff (light blue, single border)
    // - sct-defined-concept: #ccccff (light purple, double border)  
    // - sct-attribute: #ffffcc (light yellow, rounded corners)
    // - sct-property-value: #2aca76 (green for concrete values)
}
```

### SNOMED CT Diagramming Specification Compliance

The implementation follows the official SNOMED International diagramming standards:

#### Visual Notation Standards
1. **Primitive Concepts**: Single-line borders, light blue fill (#99ccff)
2. **Defined Concepts**: Double-line borders (outer white, inner light purple #ccccff)
3. **Attributes**: Rounded rectangles with light yellow fill (#ffffcc)
4. **Property Values**: Green rectangles (#2aca76) for concrete values
5. **Logical Operators**: 
   - Conjunction nodes (AND logic)
   - Equivalence nodes (≡ for defined concepts)
   - Subsumption nodes (⊑ for primitive concepts)

#### Layout Principles
- **Hierarchical Layout**: Root concept at top-left, expanding rightward and downward
- **Grouping**: Relationship groups clearly separated with group nodes
- **Connection Types**: 
  - Clear triangular arrows for IS-A relationships
  - Standard arrows for attribute relationships
  - Line markers for logical connections

### Current Limitations

#### 1. Scalability Issues
```javascript
// Fixed canvas size causes problems with complex concepts
parentDiv.svg({ settings: { width: '1000px', height: '2000px' }});

// Manual coordinate calculation leads to overlapping elements
var maxX = ((maxX < x + rectAttr.getBBox().width + 50) ? 
    x + rectAttr.getBBox().width + 50 : maxX);
```

#### 2. Non-Interactive Elements
```javascript
// Minimal click handling with just console logging
$('rect').click(function(evt){
    console.log(evt.target);
});
```

#### 3. Performance Problems
- Synchronous DOM manipulation blocks UI during rendering
- No virtual scrolling for large diagrams
- Canvas resizing requires complete re-render
- Memory leaks from unmanaged SVG elements

#### 4. Limited Export Options
```javascript
// Server-side PNG generation creates dependency
$.post(options.serverUrl.replace("snomed", "") + "util/svg2png", 
    { svgContent: svgCode }).done(function(response) {
    // Opens server-generated file
});
```

## SNOMED CT Diagramming Specification Deep Dive

### Official Visual Standards

Based on the SNOMED International Diagramming Guideline:

#### Core Diagram Elements
1. **Concept Rectangles**
   - Primitive: Single border, light background
   - Defined: Double border (necessary and sufficient conditions)
   - Width/height based on text content plus padding

2. **Logical Operators**
   - **Conjunction Dot (•)**: AND logic for multiple conditions
   - **Equivalence (≡)**: For fully defined concepts
   - **Subsumption (⊑)**: For primitive concepts

3. **Relationship Connections**
   - **IS-A relationships**: Clear triangular arrows
   - **Attribute relationships**: Standard arrows with rounded attribute boxes
   - **Role groups**: Enclosed in dotted boundaries

4. **Color Coding**
   - Primitive concepts: Light blue
   - Defined concepts: Light purple/lavender  
   - Attributes: Light yellow
   - Values: Context-dependent (green for concrete values)

### Diagram Types Supported

#### 1. Expression Diagrams
Represent a single SNOMED CT expression value
```
Concept → Equivalence → Conjunction → [Parents + Attributes]
```

#### 2. Concept Definition Diagrams  
Series of statements defining a concept using multiple expressions
```
Root Concept → Multiple Definition Statements → Complex Expressions
```

#### 3. Expression Relation Diagrams
Show relationships between two or more expressions
```
Expression A → Relationship → Expression B
```

## Modern React Implementation Strategy

### Component Architecture
```typescript
interface DiagramPanelProps {
  conceptData: ConceptData;
  selectedView: 'stated' | 'inferred' | 'reasoner';
  interactive?: boolean;
  onNodeClick?: (nodeData: DiagramNode) => void;
  onNodeCollapse?: (nodeId: string) => void;
  onExport?: (format: 'svg' | 'png' | 'pdf') => void;
}

interface DiagramNode {
  id: string;
  type: 'concept' | 'attribute' | 'value' | 'operator';
  conceptId?: string;
  term: string;
  definitionStatus?: 'Primitive' | 'Fully defined';
  position: { x: number; y: number };
  collapsed?: boolean;
  children?: DiagramNode[];
}
```

### Advanced Layout Engine
```typescript
class SMDLayoutEngine {
  private nodes: Map<string, DiagramNode> = new Map();
  private edges: DiagramEdge[] = [];
  private layoutConfig: LayoutConfig;

  constructor(config: LayoutConfig) {
    this.layoutConfig = {
      nodeSpacing: { x: 150, y: 80 },
      groupPadding: 20,
      maxWidth: 1200,
      adaptiveSpacing: true,
      collapsible: true,
      ...config
    };
  }

  calculateLayout(conceptData: ConceptData): LayoutResult {
    // 1. Parse relationships into hierarchy
    const hierarchy = this.buildHierarchy(conceptData);
    
    // 2. Calculate optimal positions using force-directed algorithm
    const positions = this.calculatePositions(hierarchy);
    
    // 3. Handle collapsing/expanding of complex subtrees
    const collapsedLayout = this.applyCollapsing(positions);
    
    // 4. Ensure SNOMED diagramming spec compliance
    return this.validateLayout(collapsedLayout);
  }

  private buildHierarchy(conceptData: ConceptData): DiagramHierarchy {
    const root = this.createConceptNode(conceptData);
    
    // Add IS-A relationships
    conceptData.relationships
      .filter(rel => rel.type.conceptId === "116680003")
      .forEach(rel => root.parents.push(this.createConceptNode(rel.target)));
    
    // Add attribute relationships with grouping
    const attributeGroups = this.groupAttributes(conceptData.relationships);
    root.attributeGroups = attributeGroups.map(group => 
      this.createAttributeGroup(group));
    
    return { root, totalNodes: this.nodes.size };
  }
}
```

### Interactive Features Implementation

#### 1. Node Clicking and Navigation
```typescript
const InteractiveDiagramNode: React.FC<DiagramNodeProps> = ({ 
  node, 
  onNavigate, 
  onCollapse 
}) => {
  const handleNodeClick = (e: React.MouseEvent) => {
    e.preventDefault();
    
    if (e.shiftKey && node.children) {
      // Shift+click to collapse/expand
      onCollapse(node.id, !node.collapsed);
    } else if (node.conceptId) {
      // Regular click to navigate
      onNavigate(node.conceptId);
    }
  };

  return (
    <g 
      className={cn(
        "diagram-node cursor-pointer transition-all duration-200",
        node.type === 'concept' && "hover:shadow-lg",
        node.collapsed && "opacity-75"
      )}
      onClick={handleNodeClick}
      onMouseEnter={() => setShowTooltip(true)}
      onMouseLeave={() => setShowTooltip(false)}
    >
      <ConceptBox 
        node={node}
        interactive={true}
        collapsed={node.collapsed}
      />
      
      {showTooltip && (
        <Tooltip node={node} />
      )}
      
      {node.children && (
        <CollapseIndicator 
          collapsed={node.collapsed}
          childCount={node.children.length}
        />
      )}
    </g>
  );
};
```

#### 2. Collapsible Node Groups
```typescript
const useCollapsibleNodes = (diagramData: DiagramData) => {
  const [collapsedNodes, setCollapsedNodes] = useState<Set<string>>(new Set());
  
  const toggleNodeCollapse = useCallback((nodeId: string, collapsed?: boolean) => {
    setCollapsedNodes(prev => {
      const next = new Set(prev);
      const shouldCollapse = collapsed ?? !next.has(nodeId);
      
      if (shouldCollapse) {
        next.add(nodeId);
      } else {
        next.delete(nodeId);
      }
      
      return next;
    });
  }, []);

  const getVisibleNodes = useCallback((allNodes: DiagramNode[]): DiagramNode[] => {
    return allNodes.filter(node => {
      // Check if any parent node is collapsed
      return !node.parentPath.some(parentId => collapsedNodes.has(parentId));
    });
  }, [collapsedNodes]);

  return {
    collapsedNodes,
    toggleNodeCollapse,
    getVisibleNodes,
    collapseAll: () => setCollapsedNodes(new Set(diagramData.groupNodes.map(n => n.id))),
    expandAll: () => setCollapsedNodes(new Set())
  };
};
```

#### 3. Zoom and Pan Controls
```typescript
const DiagramViewport: React.FC<DiagramViewportProps> = ({ 
  children, 
  initialViewBox 
}) => {
  const svgRef = useRef<SVGSVGElement>(null);
  const [transform, setTransform] = useState({ x: 0, y: 0, scale: 1 });
  
  useEffect(() => {
    if (!svgRef.current) return;
    
    const svg = svgRef.current;
    let isPanning = false;
    let startPoint = { x: 0, y: 0 };
    
    const handleWheel = (e: WheelEvent) => {
      e.preventDefault();
      const delta = e.deltaY > 0 ? 0.9 : 1.1;
      
      setTransform(prev => ({
        ...prev,
        scale: Math.min(Math.max(prev.scale * delta, 0.1), 5)
      }));
    };
    
    const handleMouseDown = (e: MouseEvent) => {
      isPanning = true;
      startPoint = { x: e.clientX, y: e.clientY };
    };
    
    const handleMouseMove = (e: MouseEvent) => {
      if (!isPanning) return;
      
      const dx = e.clientX - startPoint.x;
      const dy = e.clientY - startPoint.y;
      
      setTransform(prev => ({
        ...prev,
        x: prev.x + dx / prev.scale,
        y: prev.y + dy / prev.scale
      }));
      
      startPoint = { x: e.clientX, y: e.clientY };
    };
    
    svg.addEventListener('wheel', handleWheel);
    svg.addEventListener('mousedown', handleMouseDown);
    window.addEventListener('mousemove', handleMouseMove);
    
    return () => {
      svg.removeEventListener('wheel', handleWheel);
      svg.removeEventListener('mousedown', handleMouseDown);
      window.removeEventListener('mousemove', handleMouseMove);
    };
  }, []);

  return (
    <svg
      ref={svgRef}
      className="w-full h-full cursor-grab active:cursor-grabbing"
      viewBox={`${-transform.x} ${-transform.y} ${1000 / transform.scale} ${800 / transform.scale}`}
    >
      <g transform={`scale(${transform.scale})`}>
        {children}
      </g>
    </svg>
  );
};
```

### Space Optimization Strategies

#### 1. Smart Layout Algorithm
```typescript
interface LayoutOptimizer {
  optimizeForSpace(nodes: DiagramNode[], constraints: SpaceConstraints): OptimizedLayout;
}

class CompactLayoutEngine implements LayoutOptimizer {
  optimizeForSpace(nodes: DiagramNode[], constraints: SpaceConstraints): OptimizedLayout {
    // 1. Identify redundant or collapsible structures
    const collapsibleGroups = this.findCollapsibleGroups(nodes);
    
    // 2. Apply hierarchical clustering to group related concepts
    const clusters = this.clusterRelatedConcepts(nodes);
    
    // 3. Use space-filling algorithm (e.g., treemap-like approach)
    const compactLayout = this.applySpaceFillingLayout(clusters, constraints);
    
    // 4. Ensure readability and SNOMED compliance
    return this.validateAndAdjust(compactLayout);
  }

  private findCollapsibleGroups(nodes: DiagramNode[]): CollapsibleGroup[] {
    return nodes
      .filter(node => node.children && node.children.length > 3)
      .map(node => ({
        parentId: node.id,
        childCount: node.children!.length,
        collapsePriority: this.calculateCollapsePriority(node)
      }));
  }
}
```

#### 2. Progressive Disclosure
```typescript
const useProgressiveDisclosure = (conceptData: ConceptData) => {
  const [detailLevel, setDetailLevel] = useState<'minimal' | 'standard' | 'detailed'>('standard');
  
  const getFilteredData = useCallback((level: DetailLevel): ConceptData => {
    switch (level) {
      case 'minimal':
        return {
          ...conceptData,
          relationships: conceptData.relationships.filter(rel => 
            rel.type.conceptId === "116680003" || // IS-A only
            rel.groupId === 0 // Ungrouped attributes only
          )
        };
      
      case 'standard':
        return {
          ...conceptData,
          relationships: conceptData.relationships.filter(rel =>
            rel.groupId <= 2 // First two relationship groups
          )
        };
      
      case 'detailed':
        return conceptData; // Show everything
    }
  }, [conceptData]);

  return {
    detailLevel,
    setDetailLevel,
    filteredData: getFilteredData(detailLevel)
  };
};
```

## HTML/CSS Proof of Concept Implementation

### Modern CSS Grid-Based Layout
```typescript
const DiagramNode: React.FC<DiagramNodeProps> = ({ node, position }) => {
  const nodeStyles = {
    primitive: "bg-blue-100 border-2 border-blue-500 rounded-md",
    defined: "bg-purple-100 border-4 border-purple-500 rounded-md shadow-inner",
    attribute: "bg-yellow-100 border-2 border-yellow-500 rounded-lg",
    value: "bg-green-100 border-2 border-green-500 rounded-md"
  };

  return (
    <div
      className={cn(
        "absolute p-3 min-w-32 text-center font-sans text-sm transition-all duration-200",
        "hover:shadow-lg hover:scale-105 cursor-pointer",
        nodeStyles[node.type]
      )}
      style={{ 
        left: position.x, 
        top: position.y,
        transform: node.collapsed ? 'scale(0.8) opacity(0.6)' : 'scale(1)'
      }}
      onClick={() => handleNodeClick(node)}
    >
      {node.conceptId && (
        <div className="text-xs text-gray-600 font-mono mb-1">
          {node.conceptId}
        </div>
      )}
      <div className="font-medium text-gray-900">
        {node.term}
      </div>
      
      {node.children && node.children.length > 0 && (
        <div className="absolute -bottom-2 -right-2 w-5 h-5 bg-blue-500 text-white text-xs rounded-full flex items-center justify-center">
          {node.collapsed ? '+' : '−'}
        </div>
      )}
    </div>
  );
};
```

### SVG-Enhanced Connections
```typescript
const DiagramConnections: React.FC<ConnectionsProps> = ({ nodes, edges }) => {
  return (
    <svg className="absolute inset-0 pointer-events-none" style={{ zIndex: 1 }}>
      <defs>
        <marker
          id="arrowhead"
          markerWidth="10"
          markerHeight="7"
          refX="10"
          refY="3.5"
          orient="auto"
        >
          <polygon
            points="0 0, 10 3.5, 0 7"
            fill="#374151"
          />
        </marker>
        
        <marker
          id="clear-triangle"
          markerWidth="12"
          markerHeight="10"
          refX="12"
          refY="5"
          orient="auto"
        >
          <polygon
            points="0 0, 12 5, 0 10"
            fill="white"
            stroke="#374151"
            strokeWidth="1"
          />
        </marker>
      </defs>
      
      {edges.map(edge => (
        <g key={`${edge.from}-${edge.to}`}>
          <path
            d={calculatePath(edge.fromPos, edge.toPos, edge.type)}
            stroke="#374151"
            strokeWidth="2"
            fill="none"
            markerEnd={edge.type === 'isa' ? 'url(#clear-triangle)' : 'url(#arrowhead)'}
            className="transition-opacity duration-200 hover:stroke-blue-500"
          />
          
          {edge.label && (
            <text
              x={(edge.fromPos.x + edge.toPos.x) / 2}
              y={(edge.fromPos.y + edge.toPos.y) / 2 - 5}
              textAnchor="middle"
              className="text-xs fill-gray-600 font-medium"
            >
              {edge.label}
            </text>
          )}
        </g>
      ))}
    </svg>
  );
};
```

### Responsive Container with Virtual Scrolling
```typescript
const DiagramContainer: React.FC<DiagramContainerProps> = ({ 
  nodes, 
  viewportSize 
}) => {
  const containerRef = useRef<HTMLDivElement>(null);
  const [visibleNodes, setVisibleNodes] = useState<DiagramNode[]>([]);
  
  useEffect(() => {
    // Virtual scrolling implementation
    const updateVisibleNodes = () => {
      if (!containerRef.current) return;
      
      const container = containerRef.current;
      const viewport = {
        left: container.scrollLeft,
        top: container.scrollTop,
        right: container.scrollLeft + container.clientWidth,
        bottom: container.scrollTop + container.clientHeight
      };
      
      const visible = nodes.filter(node => {
        const nodeRect = {
          left: node.position.x,
          top: node.position.y,
          right: node.position.x + 150, // estimated node width
          bottom: node.position.y + 60   // estimated node height
        };
        
        return (
          nodeRect.right >= viewport.left &&
          nodeRect.left <= viewport.right &&
          nodeRect.bottom >= viewport.top &&
          nodeRect.top <= viewport.bottom
        );
      });
      
      setVisibleNodes(visible);
    };
    
    updateVisibleNodes();
    
    const container = containerRef.current;
    container?.addEventListener('scroll', updateVisibleNodes);
    
    return () => container?.removeEventListener('scroll', updateVisibleNodes);
  }, [nodes]);

  const diagramBounds = calculateDiagramBounds(nodes);
  
  return (
    <div
      ref={containerRef}
      className="relative overflow-auto border border-gray-300 rounded-lg bg-gray-50"
      style={{ width: '100%', height: '600px' }}
    >
      <div
        className="relative"
        style={{
          width: Math.max(diagramBounds.width, viewportSize.width),
          height: Math.max(diagramBounds.height, viewportSize.height)
        }}
      >
        <DiagramConnections nodes={visibleNodes} edges={calculateEdges(visibleNodes)} />
        
        {visibleNodes.map(node => (
          <DiagramNode
            key={node.id}
            node={node}
            position={node.position}
          />
        ))}
      </div>
    </div>
  );
};
```

## Alternative Implementation Approaches

### 1. D3.js Integration
```typescript
const D3DiagramRenderer: React.FC<D3RendererProps> = ({ conceptData }) => {
  const svgRef = useRef<SVGSVGElement>(null);
  
  useEffect(() => {
    if (!svgRef.current) return;
    
    const svg = d3.select(svgRef.current);
    
    // Clear previous content
    svg.selectAll("*").remove();
    
    // Create force simulation for automatic layout
    const simulation = d3.forceSimulation(nodes)
      .force("link", d3.forceLink(links).id(d => d.id))
      .force("charge", d3.forceManyBody().strength(-300))
      .force("center", d3.forceCenter(width / 2, height / 2))
      .force("collision", d3.forceCollide().radius(60));
    
    // Render nodes with SNOMED styling
    const nodeGroups = svg.selectAll(".node")
      .data(nodes)
      .enter()
      .append("g")
      .attr("class", "node")
      .call(d3.drag()
        .on("start", dragstarted)
        .on("drag", dragged)
        .on("end", dragended));
    
    // Apply SNOMED visual standards
    nodeGroups.append("rect")
      .attr("width", d => d.width)
      .attr("height", d => d.height)
      .attr("rx", d => d.type === 'attribute' ? 8 : 4)
      .attr("fill", d => getSnomedColor(d.type, d.definitionStatus))
      .attr("stroke", d => getSnomedStroke(d.type, d.definitionStatus));
    
    simulation.on("tick", () => {
      // Update positions on each tick
      nodeGroups.attr("transform", d => `translate(${d.x},${d.y})`);
      linkGroups.attr("d", d => generatePath(d.source, d.target));
    });
    
  }, [conceptData]);
  
  return <svg ref={svgRef} className="w-full h-full" />;
};
```

### 2. Canvas-Based High-Performance Rendering
```typescript
const CanvasDiagramRenderer: React.FC<CanvasRendererProps> = ({ 
  conceptData, 
  interactions 
}) => {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [rendererEngine] = useState(() => new DiagramRenderEngine());
  
  useEffect(() => {
    if (!canvasRef.current) return;
    
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d')!;
    
    // High-DPI support
    const devicePixelRatio = window.devicePixelRatio || 1;
    canvas.width = canvas.offsetWidth * devicePixelRatio;
    canvas.height = canvas.offsetHeight * devicePixelRatio;
    ctx.scale(devicePixelRatio, devicePixelRatio);
    
    // Render with 60fps target
    let animationId: number;
    
    const render = () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      
      rendererEngine.renderDiagram(ctx, {
        conceptData,
        viewport: getViewport(),
        interactions
      });
      
      animationId = requestAnimationFrame(render);
    };
    
    render();
    
    return () => cancelAnimationFrame(animationId);
  }, [conceptData, interactions]);
  
  return (
    <canvas
      ref={canvasRef}
      className="w-full h-full cursor-pointer"
      onClick={handleCanvasClick}
      onMouseMove={handleCanvasHover}
    />
  );
};
```

### 3. Web Components Approach
```typescript
class SnomedDiagramElement extends HTMLElement {
  private shadowRoot: ShadowRoot;
  private diagramRenderer: DiagramRenderer;
  
  constructor() {
    super();
    this.shadowRoot = this.attachShadow({ mode: 'open' });
    this.diagramRenderer = new DiagramRenderer();
  }
  
  connectedCallback() {
    this.shadowRoot.innerHTML = `
      <style>
        ${getSnomedDiagramStyles()}
      </style>
      <div class="diagram-container">
        <div class="diagram-toolbar">
          <button id="zoom-in">+</button>
          <button id="zoom-out">-</button>
          <button id="fit-to-screen">Fit</button>
          <button id="export-svg">Export SVG</button>
        </div>
        <div class="diagram-viewport">
          <svg class="diagram-canvas"></svg>
        </div>
      </div>
    `;
    
    this.setupEventListeners();
    this.renderDiagram();
  }
  
  static get observedAttributes() {
    return ['concept-data', 'selected-view', 'interactive'];
  }
  
  attributeChangedCallback(name: string, oldValue: string, newValue: string) {
    if (name === 'concept-data') {
      this.renderDiagram();
    }
  }
}

// Register custom element
customElements.define('snomed-diagram', SnomedDiagramElement);
```

## Performance Optimization Recommendations

### 1. Lazy Rendering with Intersection Observer
```typescript
const useLazyDiagramRendering = (nodes: DiagramNode[]) => {
  const [renderedNodes, setRenderedNodes] = useState<Set<string>>(new Set());
  const observerRef = useRef<IntersectionObserver>();
  
  useEffect(() => {
    observerRef.current = new IntersectionObserver(
      (entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            const nodeId = entry.target.getAttribute('data-node-id');
            if (nodeId) {
              setRenderedNodes(prev => new Set([...prev, nodeId]));
            }
          }
        });
      },
      { threshold: 0.1, rootMargin: '50px' }
    );
    
    return () => observerRef.current?.disconnect();
  }, []);
  
  return { renderedNodes, observer: observerRef.current };
};
```

### 2. Memory-Efficient Node Management
```typescript
const useNodePool = (maxNodes: number = 1000) => {
  const nodePool = useRef<DiagramNode[]>([]);
  const activeNodes = useRef<Set<string>>(new Set());
  
  const getNode = useCallback((nodeData: ConceptData): DiagramNode => {
    // Reuse pooled nodes when possible
    const availableNode = nodePool.current.find(node => !activeNodes.current.has(node.id));
    
    if (availableNode) {
      Object.assign(availableNode, nodeData);
      activeNodes.current.add(availableNode.id);
      return availableNode;
    }
    
    // Create new node if pool not full
    if (nodePool.current.length < maxNodes) {
      const newNode = createDiagramNode(nodeData);
      nodePool.current.push(newNode);
      activeNodes.current.add(newNode.id);
      return newNode;
    }
    
    throw new Error('Node pool exhausted');
  }, []);
  
  const releaseNode = useCallback((nodeId: string) => {
    activeNodes.current.delete(nodeId);
  }, []);
  
  return { getNode, releaseNode };
};
```

## Export and Sharing Capabilities

### 1. Client-Side SVG Export
```typescript
const useDiagramExport = () => {
  const exportAsSVG = useCallback((diagramElement: HTMLElement): string => {
    const svgElement = diagramElement.querySelector('svg');
    if (!svgElement) throw new Error('No SVG found');
    
    // Clone and prepare for export
    const clonedSVG = svgElement.cloneNode(true) as SVGElement;
    
    // Add SNOMED styling as embedded CSS
    const styleElement = document.createElementNS('http://www.w3.org/2000/svg', 'style');
    styleElement.textContent = getSnomedDiagramCSS();
    clonedSVG.insertBefore(styleElement, clonedSVG.firstChild);
    
    // Generate complete SVG string
    const serializer = new XMLSerializer();
    const svgString = serializer.serializeToString(clonedSVG);
    
    return `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
${svgString}`;
  }, []);
  
  const exportAsPNG = useCallback(async (diagramElement: HTMLElement): Promise<Blob> => {
    const svgString = exportAsSVG(diagramElement);
    const canvas = document.createElement('canvas');
    const ctx = canvas.getContext('2d')!;
    
    return new Promise((resolve) => {
      const img = new Image();
      img.onload = () => {
        canvas.width = img.width;
        canvas.height = img.height;
        ctx.drawImage(img, 0, 0);
        canvas.toBlob(resolve as BlobCallback, 'image/png');
      };
      img.src = 'data:image/svg+xml;base64,' + btoa(svgString);
    });
  }, [exportAsSVG]);
  
  return { exportAsSVG, exportAsPNG };
};
```

## Migration Testing Strategy

### 1. Visual Regression Testing
```typescript
describe('SNOMED Diagram Migration', () => {
  test('renders concept diagrams matching legacy output', async () => {
    const legacyOutput = await renderLegacyDiagram(mockConceptData);
    const reactOutput = await renderReactDiagram(mockConceptData);
    
    expect(reactOutput).toMatchVisualSnapshot(legacyOutput, {
      threshold: 0.95,
      allowedDifferences: ['anti-aliasing', 'font-rendering']
    });
  });
  
  test('maintains SNOMED diagramming specification compliance', () => {
    const diagram = renderDiagram(complexConceptData);
    
    // Verify primitive concept styling
    const primitiveNodes = diagram.findByType('primitive-concept');
    expect(primitiveNodes).toHaveStyle({ 
      borderStyle: 'solid',
      borderWidth: '2px',
      backgroundColor: '#99ccff'
    });
    
    // Verify defined concept styling  
    const definedNodes = diagram.findByType('defined-concept');
    expect(definedNodes).toHaveStyle({
      borderStyle: 'double',
      borderWidth: '4px',
      backgroundColor: '#ccccff'
    });
  });
});
```

### 2. Performance Benchmarking
```typescript
describe('Diagram Performance', () => {
  test('renders complex diagrams within performance budget', async () => {
    const startTime = performance.now();
    
    render(<DiagramPanel conceptData={complexConceptWith50Relationships} />);
    
    await waitFor(() => {
      expect(screen.getByTestId('diagram-canvas')).toBeInTheDocument();
    });
    
    const endTime = performance.now();
    const renderTime = endTime - startTime;
    
    expect(renderTime).toBeLessThan(2000); // 2 second budget
  });
  
  test('handles large diagrams without memory leaks', async () => {
    const initialMemory = (performance as any).memory?.usedJSHeapSize;
    
    // Render and unmount multiple large diagrams
    for (let i = 0; i < 10; i++) {
      const { unmount } = render(
        <DiagramPanel conceptData={generateLargeConceptData()} />
      );
      unmount();
    }
    
    // Force garbage collection if available
    if (global.gc) global.gc();
    
    const finalMemory = (performance as any).memory?.usedJSHeapSize;
    const memoryIncrease = finalMemory - initialMemory;
    
    expect(memoryIncrease).toBeLessThan(10 * 1024 * 1024); // 10MB limit
  });
});
```

## Conclusion and Recommendations

### Priority 1: Immediate Improvements
1. **Replace fixed SVG canvas** with responsive, adaptive layout engine
2. **Add basic interactivity** (click navigation, hover tooltips)
3. **Implement progressive disclosure** for complex diagrams
4. **Add client-side export** capabilities (SVG, PNG)

### Priority 2: Enhanced Features
1. **Collapsible node groups** with smooth animations
2. **Zoom and pan controls** with keyboard shortcuts
3. **Virtual scrolling** for performance optimization
4. **Advanced layout algorithms** (force-directed, hierarchical)

### Priority 3: Advanced Capabilities
1. **Real-time collaboration** on diagram annotations
2. **Customizable visual themes** while maintaining SNOMED compliance
3. **Integration with external tools** (export to Visio, draw.io)
4. **Accessibility enhancements** (screen reader support, keyboard navigation)

The modernized diagram implementation will provide significant improvements in usability, performance, and maintainability while preserving full compliance with SNOMED International's diagramming specification. The HTML/CSS approach combined with strategic SVG usage offers the best balance of performance, interactivity, and standards compliance.