# Taxonomy Component Design Document
## SNOMED CT Interaction Components - Migration to React

**Version:** 1.0  
**Date:** September 2025  
**Component:** Taxonomy Panel (Priority 1 Migration)

## Executive Summary

This document provides detailed design specifications for migrating the SNOMED CT Taxonomy Panel from jQuery/Bootstrap 3 to React/Next.js 15 with Tailwind CSS v4. The Taxonomy Panel is prioritized as the first component for migration due to its foundational role in SNOMED CT navigation and its complex tree-rendering requirements.

## Legacy Component Analysis

### Current Implementation (`js/taxonomyPlugin.js`)
```javascript
function taxonomyPanel(divElement, conceptId, options) {
    // Constructor-based component with direct DOM manipulation
    // Uses jQuery for all interactions and Bootstrap 3 styling
    // Handlebars templates for rendering tree structures
}
```

### Key Functionality Patterns
1. **Tree Navigation**: Hierarchical concept display with expand/collapse functionality
2. **View Toggle**: Switch between "Inferred" and "Stated" relationship views
3. **Node Interaction**: Click handlers for concept selection and navigation
4. **Drag & Drop**: Concept dragging for inter-panel communication
5. **History Management**: Navigation breadcrumb and back/forward functionality

### Template Structure Analysis
- **Main Panel** (`views/taxonomyPlugin/main.hbs`): Bootstrap 3 panel with header controls
- **Parent Nodes** (`views/taxonomyPlugin/body/parents.hbs`): Ancestor concept hierarchy
- **Child Nodes** (`views/taxonomyPlugin/body/children.hbs`): Descendant concept listing

## React Component Architecture

### Component Hierarchy
```
TaxonomyPanel (Container Component)
├── TaxonomyHeader
│   ├── ViewToggle (Inferred/Stated)
│   ├── HistoryButton
│   ├── ResetButton
│   └── SubscriberMarker
├── TaxonomyTree
│   ├── ParentNodes
│   │   └── TreeNode[]
│   ├── FocusNode
│   └── ChildNodes
│       └── TreeNode[]
└── TaxonomyConfig (Modal)
    └── OptionsPanel
```

### Core Component Specifications

#### 1. TaxonomyPanel (Main Container)
```typescript
interface TaxonomyPanelProps {
  conceptId: string;
  options: TaxonomyOptions;
  onConceptSelect?: (conceptId: string) => void;
  onDragStart?: (conceptData: ConceptData) => void;
  className?: string;
}

interface TaxonomyOptions {
  serverUrl: string;
  edition: string;
  release: string;
  selectedView: 'inferred' | 'stated';
  showIds: boolean;
  closeButton: boolean;
  collapseButton: boolean;
  subscribersMarker: boolean;
}
```

#### 2. TreeNode Component
```typescript
interface TreeNodeProps {
  concept: ConceptData;
  level: number;
  isExpanded: boolean;
  isSelected: boolean;
  isDraggable: boolean;
  onToggle: (conceptId: string) => void;
  onSelect: (conceptId: string) => void;
  onDragStart?: (concept: ConceptData) => void;
}

interface ConceptData {
  conceptId: string;
  defaultTerm: string;
  module: string;
  definitionStatus: string;
  isLeafInferred?: boolean;
  isLeafStated?: boolean;
  active: boolean;
}
```

## State Management Strategy

### Component State Structure
```typescript
interface TaxonomyState {
  focusConcept: ConceptData;
  parentConcepts: ConceptData[];
  childConcepts: ConceptData[];
  expandedNodes: Set<string>;
  selectedConcept: string | null;
  currentView: 'inferred' | 'stated';
  isLoading: boolean;
  error: string | null;
  history: string[];
}
```

### State Management Approach
- **React Query**: API state management for SNOMED CT data fetching
- **useReducer**: Complex state transitions for tree operations
- **Context API**: Inter-component communication and global settings

## API Integration Design

### Legacy jQuery AJAX Replacement
```typescript
// Legacy: jQuery AJAX calls
$.get(options.serverUrl + "/" + options.edition + "/" + options.release + "/concepts/" + conceptId)

// Modern: React Query with TypeScript
const useConceptDetails = (conceptId: string, options: TaxonomyOptions) => {
  return useQuery({
    queryKey: ['concept', conceptId, options.edition, options.release],
    queryFn: async () => {
      const response = await fetch(
        `${options.serverUrl}/${options.edition}/${options.release}/concepts/${conceptId}`
      );
      return response.json() as ConceptData;
    },
    staleTime: 5 * 60 * 1000, // 5 minutes
    gcTime: 10 * 60 * 1000, // 10 minutes
  });
};
```

## Styling Migration Strategy

### Tailwind CSS Design System
```typescript
// Design tokens matching Bootstrap 3 taxonomy panel
const taxonomyStyles = {
  panel: "bg-white border border-gray-300 rounded-md shadow-sm h-full overflow-auto m-1",
  header: "bg-gray-50 px-4 py-3 border-b border-gray-200 flex justify-between items-center",
  title: "text-sm font-semibold text-gray-900",
  controls: "flex space-x-1",
  button: "p-1 text-gray-500 hover:text-gray-700 hover:bg-gray-100 rounded-sm",
  body: "p-0 h-full overflow-auto",
  tree: "list-none p-0",
  treeNode: "flex items-center py-1 px-2 hover:bg-gray-50 cursor-pointer",
  chevron: "w-4 h-4 mr-2 transition-transform duration-200",
  nodeText: "text-sm text-gray-800 select-none",
  selected: "bg-blue-50 text-blue-800",
  dragging: "opacity-50 cursor-grabbing"
};
```

### Icon System Migration
```typescript
// Glyphicon replacements with Heroicons
import {
  ChevronRightIcon,
  ChevronDownIcon,
  ClockIcon,
  ArrowPathIcon,
  BookmarkIcon,
  XMarkIcon
} from '@heroicons/react/24/outline';

const IconMap = {
  'glyphicon-chevron-right': ChevronRightIcon,
  'glyphicon-chevron-down': ChevronDownIcon,
  'glyphicon-time': ClockIcon,
  'glyphicon-repeat': ArrowPathIcon,
  'glyphicon-bookmark': BookmarkIcon,
  'glyphicon-remove': XMarkIcon
};
```

## Event Handling Migration

### Legacy jQuery Event Handlers
```javascript
// Legacy: Direct DOM manipulation
$("#" + panel.divElement.id + "-resetButton").click(function(event) {
    panel.resetToDefault();
});
```

### Modern React Event Handlers
```typescript
// Modern: React event handling with TypeScript
const TaxonomyHeader: React.FC<TaxonomyHeaderProps> = ({ onReset, onViewToggle }) => {
  return (
    <div className={taxonomyStyles.header}>
      <button
        onClick={onReset}
        className={taxonomyStyles.button}
        type="button"
        aria-label="Reset taxonomy view"
      >
        <ArrowPathIcon className="w-4 h-4" />
      </button>
    </div>
  );
};
```

## Accessibility Enhancements

### WCAG 2.1 AA Compliance
1. **Keyboard Navigation**
   - Arrow keys for tree traversal
   - Tab/Shift+Tab for button focus
   - Enter/Space for node selection/expansion

2. **Screen Reader Support**
   - ARIA tree role implementation
   - aria-expanded states for tree nodes
   - aria-selected for focused concepts
   - aria-label descriptions for all interactive elements

3. **Focus Management**
   - Visible focus indicators
   - Logical tab order
   - Focus restoration after modal operations

### Implementation Example
```typescript
const TreeNode: React.FC<TreeNodeProps> = ({ concept, isExpanded, onToggle }) => {
  return (
    <div
      role="treeitem"
      aria-expanded={isExpanded}
      aria-selected={isSelected}
      aria-label={`${concept.defaultTerm} (${concept.conceptId})`}
      tabIndex={0}
      onKeyDown={handleKeyDown}
      className={cn(taxonomyStyles.treeNode, isSelected && taxonomyStyles.selected)}
    >
      {/* Node content */}
    </div>
  );
};
```

## Performance Optimizations

### Virtualization for Large Trees
```typescript
import { FixedSizeTree as VirtualTree } from 'react-window';

const VirtualizedTaxonomyTree: React.FC = ({ treeData }) => {
  return (
    <VirtualTree
      height={400}
      itemCount={treeData.length}
      itemSize={32}
      itemData={treeData}
      className="taxonomy-tree-container"
    >
      {TreeNodeRenderer}
    </VirtualTree>
  );
};
```

### Memoization Strategy
```typescript
const TreeNode = React.memo<TreeNodeProps>(({ concept, ...props }) => {
  // Component implementation
}, (prevProps, nextProps) => {
  return (
    prevProps.concept.conceptId === nextProps.concept.conceptId &&
    prevProps.isExpanded === nextProps.isExpanded &&
    prevProps.isSelected === nextProps.isSelected
  );
});
```

## Testing Strategy

### Unit Tests
```typescript
describe('TaxonomyPanel', () => {
  test('renders concept hierarchy correctly', () => {
    render(<TaxonomyPanel conceptId="123456789" options={mockOptions} />);
    expect(screen.getByRole('tree')).toBeInTheDocument();
  });

  test('toggles view between inferred and stated', async () => {
    const { user } = setup(<TaxonomyPanel conceptId="123456789" options={mockOptions} />);
    await user.click(screen.getByText('Stated view'));
    expect(screen.getByText('Stated')).toBeInTheDocument();
  });
});
```

### Integration Tests
- API endpoint mocking with MSW (Mock Service Worker)
- User interaction flows with React Testing Library
- Accessibility testing with jest-axe

## Migration Timeline

### Phase 1: Core Structure (Week 1)
- [ ] Set up base TaxonomyPanel component
- [ ] Implement TaxonomyHeader with controls
- [ ] Create TreeNode component foundation
- [ ] Set up Tailwind styling system

### Phase 2: Tree Functionality (Week 2)
- [ ] Implement tree rendering logic
- [ ] Add expand/collapse functionality
- [ ] Integrate API calls with React Query
- [ ] Add concept selection handling

### Phase 3: Advanced Features (Week 3)
- [ ] Implement drag & drop functionality
- [ ] Add history management
- [ ] Create configuration modal
- [ ] Add virtualization for large trees

### Phase 4: Polish & Testing (Week 4)
- [ ] Complete accessibility implementation
- [ ] Add comprehensive test coverage
- [ ] Performance optimization and profiling
- [ ] Documentation and demo integration

## Success Criteria

### Functional Requirements ✓
- [ ] Identical tree navigation behavior to legacy component
- [ ] Seamless view toggling (inferred/stated)
- [ ] Drag & drop functionality parity
- [ ] Configuration options compatibility
- [ ] API integration without breaking changes

### Non-Functional Requirements ✓
- [ ] 50% reduction in bundle size contribution
- [ ] <100ms response time for tree operations
- [ ] WCAG 2.1 AA accessibility compliance
- [ ] Cross-browser compatibility (modern browsers)
- [ ] Mobile-responsive design

## Conclusion

The Taxonomy Panel migration represents the most complex component in the modernization effort due to its sophisticated tree rendering and interaction patterns. This design document provides a comprehensive roadmap for maintaining functionality while achieving significant performance and maintainability improvements through modern React architecture and Tailwind CSS styling.