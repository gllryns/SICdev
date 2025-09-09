# Concept Details Component Design Document
## SNOMED CT Interaction Components - Migration to React

**Version:** 1.0  
**Date:** September 2025  
**Component:** Concept Details Panel (Priority 3 Migration)

## Executive Summary

This document provides detailed design specifications for migrating the SNOMED CT Concept Details Panel from jQuery/Bootstrap 3 to React/Next.js 15 with Tailwind CSS v4. The Concept Details Panel is the most comprehensive component in the suite, providing complete concept information display, editing capabilities, and advanced functionality including diagrams, expressions, and collaborative features.

## Legacy Component Analysis

### Current Implementation (`js/conceptDetailsPlugin.js`)
```javascript
function conceptDetails(divElement, conceptId, options, editable, conceptInEdition, comeFromWorklist) {
    // Most complex component with multiple operational modes:
    // - Walker mode: Read-only concept browsing
    // - Concept-details mode: Full details with editing capabilities  
    // - Editing-concept mode: Active concept authoring
    
    // Real-time collaboration via Socket.IO
    // Complex permission system (authoring, translation, inbox)
    // Multiple data views (stated, inferred, reasoner)
}
```

### Key Functionality Patterns
1. **Multi-Modal Interface**: Read-only walker, detailed viewer, and full editor modes
2. **Tabbed Navigation**: 12+ specialized tabs for different data aspects
3. **Real-time Collaboration**: Socket.IO integration for concurrent user awareness
4. **Permission System**: Role-based access control (authoring, translation, inbox permissions)
5. **Data Views**: Stated, inferred, and reasoner relationship views
6. **Advanced Authoring**: Full SNOMED CT concept creation and editing
7. **Export & Import**: Multiple export formats and workflow integration

### Template Structure Analysis
The main template (`views/conceptDetailsPlugin/main.hbs`) reveals a sophisticated tabbed interface:

#### Core Tabs Structure:
1. **Summary Tab**: High-level concept overview with parents/children/attributes
2. **Details Tab**: Complete concept data with editing panels
3. **Designation Tab**: Description management and language handling
4. **Definition Tab**: Relationship and attribute editing
5. **Authoring Support Tab**: Workflow and validation tools
6. **Diagram Tab**: Visual concept representation
7. **Expression Tab**: Compositional grammar display
8. **OWL Tab**: OWL axiom representation
9. **Refsets Tab**: Reference set membership management
10. **Members Tab**: Concept members when applicable
11. **References Tab**: Incoming references and usage
12. **History Tab**: Change tracking and version history
13. **Graph Tab**: Network visualization

### Permission-Based Features
```javascript
// Role-based feature enablement
if (options.adminUser || options.disablePermissions) {
    panel.authoring = true;
    panel.translate = true;
} else if (options.userRoles) {
    // Complex role checking for permissions like:
    // - "inbox": Workflow management access
    // - "general authoring": Concept editing rights
    // - "translation": Multi-language capabilities
}
```

## React Component Architecture

### Component Hierarchy
```
ConceptDetailsPanel (Container Component)
├── ConceptDetailsHeader
│   ├── CollaborationIndicator
│   ├── TagsDropdown  
│   ├── ActionsDropdown (Save/Promote/Workflow tools)
│   ├── HistoryButton
│   ├── ResetButton
│   └── ConfigButton
├── ConceptDetailsNavigation (Tab Navigation)
└── ConceptDetailsContent (Tab Content Router)
    ├── SummaryTab
    │   ├── ConceptOverview
    │   ├── ParentsPanel
    │   ├── AttributesPanel
    │   ├── RelationshipsPanel  
    │   └── ChildrenPanel
    ├── DetailsTab
    │   ├── EditingToolbar (if editable)
    │   ├── AttributesEditor
    │   ├── DescriptionsEditor
    │   └── RelationshipsEditor
    ├── DesignationTab
    │   └── DescriptionManager
    ├── DefinitionTab
    │   └── RelationshipEditor
    ├── AuthoringSupportTab
    │   └── WorkflowTools
    ├── DiagramTab
    │   └── ConceptDiagramCanvas
    ├── ExpressionTab
    │   └── ExpressionRenderer
    ├── OwlTab
    │   └── OwlAxiomDisplay
    ├── RefsetsTab
    │   └── RefsetMembership
    ├── MembersTab
    │   └── MembersList
    ├── ReferencesTab
    │   └── IncomingReferences
    ├── HistoryTab
    │   └── ChangeHistory
    └── GraphTab
        └── NetworkVisualization
```

### Core Component Specifications

#### 1. ConceptDetailsPanel (Main Container)
```typescript
interface ConceptDetailsPanelProps {
  conceptId: string;
  options: ConceptDetailsOptions;
  editable?: boolean;
  conceptInEdition?: ConceptData;
  comeFromWorklist?: boolean;
  onConceptChange?: (conceptId: string) => void;
  onSave?: (conceptData: ConceptData) => void;
  className?: string;
}

interface ConceptDetailsOptions {
  serverUrl: string;
  edition: string;
  release: string;
  selectedView: 'stated' | 'inferred' | 'reasoner';
  showIds: boolean;
  displayInactiveDescriptions: boolean;
  displaySynonyms: boolean;
  displayChildren: boolean;
  langRefset: string;
  defaultLangRefset: string;
  userRoles: string[];
  adminUser: boolean;
  disablePermissions: boolean;
  project: ProjectConfiguration;
}

interface ConceptData {
  conceptId: string;
  defaultTerm: string;
  definitionStatus: 'Primitive' | 'Fully defined';
  module: string;
  active: boolean;
  descriptions: Description[];
  relationships: Relationship[];
  statedRelationships: Relationship[];
  inferredRelationships: Relationship[];
  parents: ConceptReference[];
  children: ConceptReference[];
  attributes: Attribute[];
  refsetMemberships: RefsetMembership[];
  effectiveTime: string;
}
```

#### 2. Tab Navigation System
```typescript
interface ConceptDetailsTab {
  id: string;
  label: string;
  component: React.ComponentType<any>;
  visible: boolean;
  permissions?: string[];
  badge?: number | string;
}

const useConceptDetailsTabs = (permissions: UserPermissions, conceptData: ConceptData) => {
  const baseTabs: ConceptDetailsTab[] = [
    {
      id: 'summary',
      label: 'Summary',
      component: SummaryTab,
      visible: !conceptData.editable,
      permissions: []
    },
    {
      id: 'details', 
      label: 'Details',
      component: DetailsTab,
      visible: true,
      permissions: []
    },
    {
      id: 'designation',
      label: 'Designation', 
      component: DesignationTab,
      visible: true,
      permissions: []
    },
    {
      id: 'definition',
      label: 'Definition',
      component: DefinitionTab, 
      visible: true,
      permissions: []
    },
    {
      id: 'authoring-support',
      label: 'Authoring Support',
      component: AuthoringSupportTab,
      visible: permissions.authoring,
      permissions: ['general authoring']
    },
    // ... additional tabs
  ];

  return baseTabs.filter(tab => 
    tab.visible && 
    (tab.permissions.length === 0 || tab.permissions.some(p => permissions[p]))
  );
};
```

#### 3. Real-time Collaboration System
```typescript
interface CollaborationState {
  currentUsers: CollaborativeUser[];
  isConnected: boolean;
  lastActivity: number;
}

interface CollaborativeUser {
  userId: string;
  username: string;
  color: string;
  lastSeen: number;
  currentTab?: string;
}

const useCollaboration = (conceptId: string, serverUrl: string) => {
  const [collaborationState, setCollaborationState] = useState<CollaborationState>({
    currentUsers: [],
    isConnected: false,
    lastActivity: Date.now()
  });

  useEffect(() => {
    const socket = io(serverUrl.replace("/api/snomed", ""), {
      path: "/api/socket.io/"
    });

    socket.emit('join-concept', conceptId);
    
    socket.on('user-joined', (user: CollaborativeUser) => {
      setCollaborationState(prev => ({
        ...prev,
        currentUsers: [...prev.currentUsers.filter(u => u.userId !== user.userId), user]
      }));
    });

    socket.on('user-left', (userId: string) => {
      setCollaborationState(prev => ({
        ...prev,
        currentUsers: prev.currentUsers.filter(u => u.userId !== userId)
      }));
    });

    return () => {
      socket.emit('leave-concept', conceptId);
      socket.disconnect();
    };
  }, [conceptId, serverUrl]);

  return collaborationState;
};
```

## State Management Strategy

### Complex State Structure
```typescript
interface ConceptDetailsState {
  // Core concept data
  conceptData: ConceptData | null;
  isLoading: boolean;
  error: string | null;
  
  // Editing state
  isEditing: boolean;
  hasUnsavedChanges: boolean;
  editableFields: Set<string>;
  validationErrors: ValidationError[];
  
  // View configuration  
  activeTab: string;
  selectedView: 'stated' | 'inferred' | 'reasoner';
  showIds: boolean;
  displayOptions: DisplayOptions;
  
  // Multi-data loading states
  loadingStates: {
    descriptions: boolean;
    relationships: boolean; 
    parents: boolean;
    children: boolean;
    references: boolean;
    history: boolean;
    members: boolean;
    diagram: boolean;
  };
  
  // Collaboration
  collaborationState: CollaborationState;
  
  // Navigation and history
  navigationHistory: string[];
  currentHistoryIndex: number;
  
  // Clipboard and operations
  clipboard: ClipboardData | null;
  pendingOperations: PendingOperation[];
}
```

### State Management Approach
```typescript
const useConceptDetails = (conceptId: string, options: ConceptDetailsOptions) => {
  const [state, dispatch] = useReducer(conceptDetailsReducer, initialState);
  
  // Primary concept data query
  const conceptQuery = useQuery({
    queryKey: ['concept', conceptId, options.edition, options.release],
    queryFn: () => fetchConceptDetails(conceptId, options),
    staleTime: 60000, // 1 minute
    gcTime: 300000, // 5 minutes
  });
  
  // Additional data queries (conditional loading)
  const descriptionsQuery = useQuery({
    queryKey: ['concept-descriptions', conceptId],
    queryFn: () => fetchConceptDescriptions(conceptId, options),
    enabled: state.activeTab === 'designation' || state.activeTab === 'details',
  });
  
  const relationshipsQuery = useQuery({
    queryKey: ['concept-relationships', conceptId, options.selectedView],
    queryFn: () => fetchConceptRelationships(conceptId, options),
    enabled: state.activeTab === 'definition' || state.activeTab === 'details',
  });
  
  // Tab-specific data loading
  useEffect(() => {
    if (state.activeTab === 'history' && !state.loadingStates.history) {
      dispatch({ type: 'LOAD_HISTORY_START' });
      fetchConceptHistory(conceptId, options).then(history => {
        dispatch({ type: 'LOAD_HISTORY_SUCCESS', payload: history });
      });
    }
  }, [state.activeTab, conceptId]);
  
  return {
    state,
    conceptData: conceptQuery.data,
    isLoading: conceptQuery.isLoading,
    error: conceptQuery.error,
    dispatch
  };
};
```

## API Integration Design

### Multi-Endpoint Data Loading
```typescript
// Concept data fetching with conditional loading
const apiQueries = {
  concept: useQuery(['concept', conceptId], () => 
    fetch(`${serverUrl}/${edition}/${release}/concepts/${conceptId}`).then(r => r.json())
  ),
  
  parents: useQuery(['concept-parents', conceptId, selectedView], () =>
    fetch(`${serverUrl}/${edition}/${release}/concepts/${conceptId}/parents?form=${selectedView}`)
      .then(r => r.json()),
    { enabled: activeTab === 'summary' || activeTab === 'details' }
  ),
  
  children: useQuery(['concept-children', conceptId, selectedView], () =>
    fetch(`${serverUrl}/${edition}/${release}/concepts/${conceptId}/children?form=${selectedView}`)
      .then(r => r.json()),
    { enabled: activeTab === 'summary' }
  ),
  
  references: useQuery(['concept-references', conceptId], () =>
    fetch(`${serverUrl}/${edition}/${release}/concepts/${conceptId}/references`)
      .then(r => r.json()),
    { enabled: activeTab === 'references' }
  ),
  
  history: useQuery(['concept-history', conceptId], () =>
    fetch(`${serverUrl}/${edition}/${release}/concepts/${conceptId}/history`)
      .then(r => r.json()),
    { enabled: activeTab === 'history' }
  ),
  
  members: useQuery(['concept-members', conceptId], () =>
    fetch(`${serverUrl}/${edition}/${release}/concepts/${conceptId}/members`)
      .then(r => r.json()),
    { enabled: activeTab === 'members' }
  )
};
```

### Editing Operations
```typescript
const useConceptMutations = (conceptId: string, options: ConceptDetailsOptions) => {
  const queryClient = useQueryClient();
  
  const saveConcept = useMutation({
    mutationFn: (conceptData: ConceptData) =>
      fetch(`${options.serverUrl}/${options.edition}/${options.release}/concepts/${conceptId}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(conceptData)
      }).then(r => r.json()),
    
    onSuccess: () => {
      // Invalidate related queries
      queryClient.invalidateQueries(['concept', conceptId]);
      queryClient.invalidateQueries(['concept-parents', conceptId]);
      queryClient.invalidateQueries(['concept-children', conceptId]);
    }
  });
  
  const addDescription = useMutation({
    mutationFn: (description: Description) =>
      fetch(`${options.serverUrl}/${options.edition}/${options.release}/concepts/${conceptId}/descriptions`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(description)
      }).then(r => r.json()),
    
    onSuccess: () => {
      queryClient.invalidateQueries(['concept-descriptions', conceptId]);
    }
  });
  
  return { saveConcept, addDescription };
};
```

## Styling Migration Strategy

### Tailwind CSS Design System
```typescript
// Complex layout styles for tabbed interface
const conceptDetailsStyles = {
  panel: "bg-white border border-gray-300 rounded-md shadow-sm h-full m-1",
  header: "bg-gray-50 px-4 py-3 border-b border-gray-200 flex justify-between items-center",
  title: "text-sm font-semibold text-gray-900 flex items-center gap-2",
  
  // Collaboration indicators
  collaborationIndicator: {
    container: "relative inline-flex items-center",
    badge: "absolute -top-1 -right-1 h-3 w-3 rounded-full",
    online: "bg-green-500",
    offline: "bg-gray-400"
  },
  
  // Tab navigation
  tabNavigation: {
    container: "border-b border-gray-200",
    tabsList: "flex space-x-8 overflow-x-auto",
    tab: "py-2 px-1 border-b-2 font-medium text-sm whitespace-nowrap",
    tabActive: "border-blue-500 text-blue-600",
    tabInactive: "border-transparent text-gray-500 hover:text-gray-700 hover:border-gray-300"
  },
  
  // Content panels
  tabContent: {
    container: "p-4 h-full overflow-auto",
    summaryLayout: "grid grid-cols-1 lg:grid-cols-3 gap-6",
    detailsLayout: "flex gap-4",
    editingSidebar: "w-64 border border-gray-200 rounded-md p-4 bg-gray-50",
    mainContent: "flex-1 space-y-4"
  },
  
  // Summary tab specific
  summaryPanels: {
    parentsPanel: "border-2 border-blue-500 rounded-md p-4 max-h-80 overflow-auto",
    attributesPanel: "bg-blue-600 text-white rounded-md p-4 border-2 border-blue-500",
    relationshipsPanel: "bg-blue-50 rounded-md p-4 border-2 border-blue-500",
    childrenPanel: "border-2 border-blue-500 rounded-md p-4 max-h-80 overflow-auto"
  },
  
  // Concept display
  conceptDisplay: {
    conceptTitle: "text-lg font-semibold text-gray-900 flex items-center gap-2",
    conceptId: "text-sm font-mono text-gray-600 bg-gray-100 px-2 py-1 rounded",
    definitionStatus: {
      primitive: "text-orange-600 bg-orange-100",
      defined: "text-green-600 bg-green-100"
    },
    dragIcon: "text-gray-400 hover:text-gray-600 cursor-grab"
  },
  
  // Actions and controls
  actionButtons: {
    primary: "bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md",
    secondary: "bg-gray-200 hover:bg-gray-300 text-gray-900 px-4 py-2 rounded-md",
    danger: "bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-md"
  },
  
  // Data tables
  dataTable: {
    container: "overflow-hidden shadow ring-1 ring-black ring-opacity-5 rounded-lg",
    table: "min-w-full divide-y divide-gray-300",
    header: "bg-gray-50",
    headerCell: "px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider",
    row: "bg-white even:bg-gray-50",
    cell: "px-6 py-4 whitespace-nowrap text-sm text-gray-900"
  }
};
```

### Tab Content Components
```typescript
const SummaryTab: React.FC<SummaryTabProps> = ({ conceptData, selectedView }) => {
  return (
    <div className={conceptDetailsStyles.tabContent.container}>
      <div className="flex justify-end mb-4">
        <ViewToggle 
          value={selectedView} 
          onChange={onViewChange}
          options={['stated', 'inferred', 'reasoner']} 
        />
      </div>
      
      <div className={conceptDetailsStyles.tabContent.summaryLayout}>
        {/* Parents Panel */}
        <div className={conceptDetailsStyles.summaryPanels.parentsPanel}>
          <h4 className="font-semibold text-gray-900 mb-3">Parents</h4>
          <ParentsPanel 
            parents={conceptData.parents} 
            view={selectedView}
            onConceptSelect={onConceptSelect} 
          />
        </div>
        
        {/* Attributes & Relationships Row */}
        <div className="lg:col-span-2 flex gap-4">
          <div className={conceptDetailsStyles.summaryPanels.attributesPanel}>
            <h4 className="font-semibold mb-3">Attributes</h4>
            <AttributesPanel attributes={conceptData.attributes} />
          </div>
          
          <div className={conceptDetailsStyles.summaryPanels.relationshipsPanel}>
            <h4 className="font-semibold text-gray-900 mb-3">Relationships</h4>
            <RelationshipsPanel 
              relationships={conceptData.relationships} 
              view={selectedView} 
            />
          </div>
        </div>
        
        {/* Children Panel */}
        <div className={`${conceptDetailsStyles.summaryPanels.childrenPanel} lg:col-span-3`}>
          <h4 className="font-semibold text-gray-900 mb-3">
            Children 
            <span className="text-sm text-gray-500 ml-2">
              ({conceptData.children?.length || 0})
            </span>
          </h4>
          <ChildrenPanel 
            children={conceptData.children} 
            onConceptSelect={onConceptSelect}
          />
        </div>
      </div>
    </div>
  );
};
```

## Advanced Features Implementation

### Real-time Collaboration
```typescript
const CollaborationIndicator: React.FC<CollaborationIndicatorProps> = ({ 
  currentUsers, 
  isConnected 
}) => {
  const [showUsers, setShowUsers] = useState(false);
  
  return (
    <div className="relative">
      <button
        onClick={() => setShowUsers(!showUsers)}
        className={cn(
          "flex items-center gap-2 px-3 py-1 rounded-md text-sm",
          isConnected ? "text-green-600 bg-green-50" : "text-red-600 bg-red-50"
        )}
      >
        <EyeIcon className="h-4 w-4" />
        {currentUsers.length}
        <ChevronDownIcon className="h-4 w-4" />
      </button>
      
      {showUsers && (
        <div className="absolute right-0 top-full mt-2 w-64 bg-white rounded-md shadow-lg border border-gray-200 z-50">
          <div className="p-3 border-b border-gray-200">
            <h4 className="text-sm font-medium text-gray-900">Viewing now:</h4>
          </div>
          <div className="p-2 space-y-2 max-h-32 overflow-y-auto">
            {currentUsers.map(user => (
              <div key={user.userId} className="flex items-center gap-2">
                <div 
                  className="w-3 h-3 rounded-full"
                  style={{ backgroundColor: user.color }}
                />
                <span className="text-sm text-gray-700">{user.username}</span>
                <span className="text-xs text-gray-500 ml-auto">
                  {formatDistanceToNow(user.lastSeen)} ago
                </span>
              </div>
            ))}
          </div>
          <div className="p-2 border-t border-gray-200">
            <button className="text-sm text-blue-600 hover:text-blue-800">
              Open chat
            </button>
          </div>
        </div>
      )}
    </div>
  );
};
```

### Diagram Integration
```typescript
const DiagramTab: React.FC<DiagramTabProps> = ({ conceptId, selectedView }) => {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [diagramData, setDiagramData] = useState(null);
  
  const diagramQuery = useQuery({
    queryKey: ['concept-diagram', conceptId, selectedView],
    queryFn: () => fetchConceptDiagram(conceptId, selectedView),
    enabled: true
  });
  
  useEffect(() => {
    if (diagramQuery.data && canvasRef.current) {
      // Initialize diagram rendering library (e.g., D3, Cytoscape, or custom)
      renderConceptDiagram(canvasRef.current, diagramQuery.data);
    }
  }, [diagramQuery.data]);
  
  return (
    <div className={conceptDetailsStyles.tabContent.container}>
      <div className="flex justify-end mb-4">
        <span className="text-sm text-gray-600">
          View: {selectedView}
        </span>
      </div>
      <div className="h-96 border border-gray-200 rounded-md">
        <canvas 
          ref={canvasRef} 
          className="w-full h-full"
          aria-label="Concept relationship diagram"
        />
      </div>
    </div>
  );
};
```

### Expression Rendering
```typescript
const ExpressionTab: React.FC<ExpressionTabProps> = ({ conceptData, selectedView }) => {
  const expressionQuery = useQuery({
    queryKey: ['concept-expression', conceptData.conceptId, selectedView],
    queryFn: () => generateConceptExpression(conceptData, selectedView)
  });
  
  const renderExpression = (expression: string) => {
    // Convert SNOMED CT compositional grammar to rich HTML
    return expression
      .replace(/(\d+)\s*\|([^|]+)\|/g, '<code class="concept-id">$1</code> |<span class="concept-term">$2</span>|')
      .replace(/===|AND|OR/g, '<span class="logical-operator">$&</span>')
      .replace(/\(\s*|\s*\)/g, '<span class="parenthesis">$&</span>');
  };
  
  return (
    <div className={conceptDetailsStyles.tabContent.container}>
      <div className="flex justify-end mb-4">
        <span className="text-sm text-gray-600">
          View: {selectedView}
        </span>
      </div>
      <div className="bg-gray-50 border border-gray-200 rounded-md p-4 font-mono text-sm">
        {expressionQuery.isLoading ? (
          <div className="text-gray-500">Generating expression...</div>
        ) : expressionQuery.error ? (
          <div className="text-red-600">Error generating expression</div>
        ) : (
          <div 
            dangerouslySetInnerHTML={{ 
              __html: renderExpression(expressionQuery.data) 
            }}
          />
        )}
      </div>
    </div>
  );
};
```

## Accessibility Enhancements

### WCAG 2.1 AA Implementation
```typescript
const ConceptDetailsNavigation: React.FC<NavigationProps> = ({ 
  tabs, 
  activeTab, 
  onTabChange 
}) => {
  return (
    <div role="tablist" className={conceptDetailsStyles.tabNavigation.container}>
      <div className={conceptDetailsStyles.tabNavigation.tabsList}>
        {tabs.map((tab, index) => (
          <button
            key={tab.id}
            id={`tab-${tab.id}`}
            role="tab"
            aria-selected={activeTab === tab.id}
            aria-controls={`tabpanel-${tab.id}`}
            tabIndex={activeTab === tab.id ? 0 : -1}
            onClick={() => onTabChange(tab.id)}
            onKeyDown={(e) => handleTabKeyDown(e, index, tabs, onTabChange)}
            className={cn(
              conceptDetailsStyles.tabNavigation.tab,
              activeTab === tab.id 
                ? conceptDetailsStyles.tabNavigation.tabActive
                : conceptDetailsStyles.tabNavigation.tabInactive
            )}
          >
            {tab.label}
            {tab.badge && (
              <span className="ml-2 bg-blue-100 text-blue-800 text-xs px-2 py-1 rounded-full">
                {tab.badge}
              </span>
            )}
          </button>
        ))}
      </div>
    </div>
  );
};

const handleTabKeyDown = (
  e: React.KeyboardEvent, 
  currentIndex: number, 
  tabs: ConceptDetailsTab[], 
  onTabChange: (tabId: string) => void
) => {
  let newIndex = currentIndex;
  
  switch (e.key) {
    case 'ArrowLeft':
      e.preventDefault();
      newIndex = currentIndex > 0 ? currentIndex - 1 : tabs.length - 1;
      break;
    case 'ArrowRight':
      e.preventDefault();
      newIndex = currentIndex < tabs.length - 1 ? currentIndex + 1 : 0;
      break;
    case 'Home':
      e.preventDefault();
      newIndex = 0;
      break;
    case 'End':
      e.preventDefault();
      newIndex = tabs.length - 1;
      break;
  }
  
  if (newIndex !== currentIndex) {
    onTabChange(tabs[newIndex].id);
  }
};
```

## Performance Optimizations

### Lazy Loading and Code Splitting
```typescript
// Dynamic imports for tab components to reduce initial bundle size
const TabComponents = {
  summary: lazy(() => import('./tabs/SummaryTab')),
  details: lazy(() => import('./tabs/DetailsTab')),
  designation: lazy(() => import('./tabs/DesignationTab')),
  definition: lazy(() => import('./tabs/DefinitionTab')),
  'authoring-support': lazy(() => import('./tabs/AuthoringSupportTab')),
  diagram: lazy(() => import('./tabs/DiagramTab')),
  expression: lazy(() => import('./tabs/ExpressionTab')),
  owl: lazy(() => import('./tabs/OwlTab')),
  refsets: lazy(() => import('./tabs/RefsetsTab')),
  members: lazy(() => import('./tabs/MembersTab')),
  references: lazy(() => import('./tabs/ReferencesTab')),
  history: lazy(() => import('./tabs/HistoryTab')),
  graph: lazy(() => import('./tabs/GraphTab'))
};

const ConceptDetailsContent: React.FC<ContentProps> = ({ activeTab }) => {
  const TabComponent = TabComponents[activeTab];
  
  return (
    <div 
      role="tabpanel" 
      id={`tabpanel-${activeTab}`}
      aria-labelledby={`tab-${activeTab}`}
    >
      <Suspense fallback={
        <div className="flex items-center justify-center py-12">
          <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-500"></div>
          <span className="ml-3 text-gray-600">Loading...</span>
        </div>
      }>
        <TabComponent />
      </Suspense>
    </div>
  );
};
```

### Data Caching Strategy
```typescript
const useConceptDetailsCache = (conceptId: string) => {
  const queryClient = useQueryClient();
  
  // Prefetch related data when component mounts
  useEffect(() => {
    // Prefetch parents and children for summary tab
    queryClient.prefetchQuery(['concept-parents', conceptId]);
    queryClient.prefetchQuery(['concept-children', conceptId]);
  }, [conceptId, queryClient]);
  
  // Cache invalidation strategy
  const invalidateConceptData = useCallback(() => {
    queryClient.invalidateQueries(['concept', conceptId]);
    queryClient.invalidateQueries(['concept-parents', conceptId]);
    queryClient.invalidateQueries(['concept-children', conceptId]);
    queryClient.invalidateQueries(['concept-descriptions', conceptId]);
    queryClient.invalidateQueries(['concept-relationships', conceptId]);
  }, [conceptId, queryClient]);
  
  return { invalidateConceptData };
};
```

## Testing Strategy

### Unit Tests
```typescript
describe('ConceptDetailsPanel', () => {
  test('renders with concept data', () => {
    render(
      <ConceptDetailsPanel 
        conceptId="123456789" 
        options={mockOptions} 
      />
    );
    
    expect(screen.getByRole('tablist')).toBeInTheDocument();
    expect(screen.getByRole('tab', { name: 'Summary' })).toBeInTheDocument();
  });
  
  test('switches tabs correctly', async () => {
    const { user } = setup(
      <ConceptDetailsPanel 
        conceptId="123456789" 
        options={mockOptions} 
      />
    );
    
    await user.click(screen.getByRole('tab', { name: 'Details' }));
    
    expect(screen.getByRole('tabpanel')).toHaveAttribute('id', 'tabpanel-details');
  });
  
  test('handles collaboration updates', async () => {
    const mockSocket = createMockSocket();
    render(
      <ConceptDetailsPanel 
        conceptId="123456789" 
        options={mockOptions} 
      />
    );
    
    act(() => {
      mockSocket.emit('user-joined', {
        userId: 'user2',
        username: 'Test User',
        color: '#ff0000'
      });
    });
    
    expect(screen.getByText('Test User')).toBeInTheDocument();
  });
});
```

### Integration Tests
```typescript
describe('ConceptDetailsPanel Integration', () => {
  test('loads and displays concept data from API', async () => {
    const conceptData = createMockConceptData();
    server.use(
      rest.get('*/concepts/:conceptId', (req, res, ctx) => {
        return res(ctx.json(conceptData));
      })
    );
    
    render(<ConceptDetailsPanel conceptId="123456789" options={mockOptions} />);
    
    await waitFor(() => {
      expect(screen.getByText(conceptData.defaultTerm)).toBeInTheDocument();
    });
  });
});
```

## Migration Timeline

### Phase 1: Core Infrastructure (Week 1)
- [ ] Set up base ConceptDetailsPanel with tab navigation
- [ ] Implement state management and API integration
- [ ] Create SummaryTab and DetailsTab foundations
- [ ] Set up collaboration system architecture

### Phase 2: Essential Tabs (Week 2)  
- [ ] Complete SummaryTab with all panels
- [ ] Implement DetailsTab with editing capabilities
- [ ] Create DesignationTab for description management
- [ ] Add DefinitionTab for relationship editing

### Phase 3: Advanced Features (Week 3)
- [ ] Implement remaining specialized tabs
- [ ] Add diagram and expression rendering
- [ ] Integrate collaborative features and real-time updates
- [ ] Create export and workflow tools

### Phase 4: Polish & Testing (Week 4)
- [ ] Complete accessibility implementation  
- [ ] Add comprehensive test coverage
- [ ] Performance optimization and code splitting
- [ ] Integration testing and bug fixes

## Success Criteria

### Functional Requirements ✓
- [ ] All 13 tabs render and function correctly
- [ ] Real-time collaboration with user awareness
- [ ] Complete editing capabilities for authorized users
- [ ] Diagram and expression generation working
- [ ] Export functionality to all supported formats

### Performance Requirements ✓
- [ ] <2s initial load time for concept data
- [ ] Lazy loading reduces initial bundle by 60%
- [ ] Smooth tab switching with <200ms delays
- [ ] Efficient data caching and invalidation

### Accessibility Requirements ✓
- [ ] Full keyboard navigation through all tabs
- [ ] Screen reader support with proper ARIA labels
- [ ] Focus management during tab switching
- [ ] Color contrast compliance for all UI elements

## Conclusion

The Concept Details Panel represents the most complex component migration in the modernization effort. Its comprehensive feature set, including collaborative editing, multiple data views, specialized tabs, and advanced visualization capabilities, requires careful architectural planning and systematic implementation. The React migration will provide significant improvements in maintainability, performance, and user experience while preserving the full functionality that makes this component essential for SNOMED CT authoring and analysis workflows.