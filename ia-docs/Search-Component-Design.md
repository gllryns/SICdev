# Search Component Design Document
## SNOMED CT Interaction Components - Migration to React

**Version:** 1.0  
**Date:** September 2025  
**Component:** Search Panel (Priority 2 Migration)

## Executive Summary

This document provides detailed design specifications for migrating the SNOMED CT Search Panel from jQuery/Bootstrap 3 to React/Next.js 15 with Tailwind CSS v4. The Search Panel is the second component in the migration priority due to its critical role in SNOMED CT term discovery and its complex filtering and result display mechanisms.

## Legacy Component Analysis

### Current Implementation (`js/searchPlugin.js`)
```javascript
function searchPanel(divElement, options) {
    // Constructor-based component with jQuery debounced search
    // Real-time search with 500ms delay
    // Multiple search modes and filtering options
}
```

### Key Functionality Patterns
1. **Real-time Search**: Debounced search with 500ms delay (`setTimeout` pattern)
2. **Multiple Search Modes**: Full text, partial matching, and regex search
3. **Advanced Filtering**: Status filters (active/inactive), language stemmers, semantic tags
4. **Result Display**: Paginated table results with concept metadata
5. **Export Functionality**: Results export to briefcase system
6. **Search History**: Recent searches with timestamps and popover display

### Template Structure Analysis
- **Main Panel** (`views/searchPlugin/aux.hbs`): Split-pane layout with options sidebar and results area
- **Alternative Layout** (`views/searchPlugin/main.hbs`): Full-width layout with horizontal filter bar
- **Search Options**: Dropdowns for search mode, language, and status filters
- **Results Table**: Dynamic table population with concept data

### Search Modes Identified
1. **Full Text Search**: Complete text matching with language stemming support
2. **Partial Matching**: Substring-based concept discovery
3. **Regular Expression**: Advanced pattern-based search for power users
4. **Language Stemming**: Danish, English, Spanish, Swedish language support

## React Component Architecture

### Component Hierarchy
```
SearchPanel (Container Component)
├── SearchHeader
│   ├── HistoryButton
│   ├── ConfigButton
│   └── SubscriberMarker
├── SearchLayout
│   ├── SearchOptionsPanel
│   │   ├── SearchModeSelector
│   │   ├── StatusFilter
│   │   ├── LanguageFilter
│   │   ├── ExportOptions
│   │   └── GroupByToggle
│   └── SearchResultsArea
│       ├── SearchInput
│       ├── SearchFilters (Active filters display)
│       ├── SearchResults
│       │   └── ResultsTable
│       │       └── ConceptRow[]
│       └── ResultsPagination
└── SearchConfigModal
    └── AdvancedOptionsPanel
```

### Core Component Specifications

#### 1. SearchPanel (Main Container)
```typescript
interface SearchPanelProps {
  options: SearchOptions;
  onConceptSelect?: (conceptId: string, term: string) => void;
  onSearchResult?: (results: SearchResult[]) => void;
  className?: string;
}

interface SearchOptions {
  serverUrl: string;
  edition: string;
  release: string;
  searchMode: 'fullText' | 'partialMatching' | 'regex';
  searchLang: 'danish' | 'english' | 'spanish' | 'swedish';
  statusSearchFilter: 'activeOnly' | 'activeInactive' | 'inactiveOnly';
  semTagFilter: string;
  langFilter: string;
  moduleFilter: string;
  refsetFilter: string;
  groupByConcept: boolean;
  closeButton: boolean;
  subscribersMarker: boolean;
}
```

#### 2. SearchInput Component
```typescript
interface SearchInputProps {
  value: string;
  onChange: (value: string) => void;
  onSearch: (query: string) => void;
  onClear: () => void;
  placeholder?: string;
  debounceMs?: number;
  minLength?: number;
  isSearching: boolean;
}

interface SearchResult {
  conceptId: string;
  term: string;
  definitionStatus: string;
  module: string;
  active: boolean;
  descriptions: Description[];
}
```

#### 3. SearchResults Component
```typescript
interface SearchResultsProps {
  results: SearchResult[];
  isLoading: boolean;
  error: string | null;
  onConceptSelect: (conceptId: string, term: string) => void;
  groupByConcept: boolean;
  pagination: PaginationState;
  onPageChange: (page: number) => void;
}

interface PaginationState {
  currentPage: number;
  pageSize: number;
  totalItems: number;
  totalPages: number;
}
```

## State Management Strategy

### Component State Structure
```typescript
interface SearchState {
  // Search input and query
  searchQuery: string;
  isSearching: boolean;
  searchError: string | null;
  
  // Search configuration
  searchMode: SearchMode;
  statusFilter: StatusFilter;
  languageFilter: LanguageFilter;
  activeFilters: ActiveFilter[];
  groupByConcept: boolean;
  
  // Results management
  results: SearchResult[];
  totalResults: number;
  currentPage: number;
  pageSize: number;
  
  // History management
  searchHistory: HistoryEntry[];
  
  // UI state
  showHistory: boolean;
  showConfig: boolean;
  exportOptions: ExportState;
}

interface HistoryEntry {
  query: string;
  timestamp: number;
  resultCount: number;
  filters: ActiveFilter[];
}
```

### State Management Approach
- **React Query**: API state management for search requests and caching
- **useReducer**: Complex state transitions for search configuration
- **Custom Hooks**: Debounced search, history management, and filter state
- **Context API**: Inter-component communication and global search settings

## API Integration Design

### Legacy jQuery AJAX Replacement
```typescript
// Legacy: jQuery AJAX with manual debouncing
$('#searchBox').keyup(function () {
    clearTimeout(thread);
    thread = setTimeout(function () {
        panel.search($.trim($this.val()), 0, 100, false);
    }, 500);
});

// Modern: React Query with debounced hook
const useSearchTerms = (
  query: string, 
  options: SearchOptions,
  debounceMs: number = 500
) => {
  const debouncedQuery = useDebounce(query, debounceMs);
  
  return useQuery({
    queryKey: ['search', debouncedQuery, options],
    queryFn: async () => {
      if (debouncedQuery.length < 3) return [];
      
      const searchParams = new URLSearchParams({
        q: debouncedQuery,
        mode: options.searchMode,
        lang: options.searchLang,
        status: options.statusSearchFilter,
        limit: '100',
        offset: '0'
      });
      
      const response = await fetch(
        `${options.serverUrl}/${options.edition}/${options.release}/search?${searchParams}`
      );
      
      if (!response.ok) {
        throw new Error(`Search failed: ${response.status}`);
      }
      
      return response.json() as SearchResult[];
    },
    enabled: debouncedQuery.length >= 3,
    staleTime: 30000, // 30 seconds
    gcTime: 300000, // 5 minutes
  });
};
```

### Search Debouncing Hook
```typescript
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}
```

## Styling Migration Strategy

### Tailwind CSS Design System
```typescript
// Design tokens for search panel layout
const searchStyles = {
  panel: "bg-white border border-gray-300 rounded-md shadow-sm h-full m-1",
  header: "bg-gray-50 px-4 py-3 border-b border-gray-200 flex justify-between items-center",
  title: "text-sm font-semibold text-gray-900",
  
  // Split layout styles
  splitContainer: "flex h-full gap-4 p-4",
  optionsPanel: "w-1/3 border border-gray-200 rounded-md p-4 bg-gray-50",
  resultsPanel: "w-2/3 flex flex-col",
  
  // Search input styles
  searchContainer: "relative mb-4",
  searchInput: "w-full px-4 py-2 pr-10 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:border-blue-500",
  searchIcon: "absolute right-3 top-2.5 h-5 w-5 text-gray-400",
  clearButton: "absolute right-3 top-2.5 h-5 w-5 text-gray-400 hover:text-gray-600 cursor-pointer",
  
  // Filter styles
  filterSection: "mb-6",
  filterTitle: "text-sm font-medium text-gray-900 mb-3",
  dropdown: "w-full px-3 py-2 border border-gray-300 rounded-md bg-white text-sm",
  checkbox: "flex items-center gap-2 mb-2",
  
  // Results styles
  resultsContainer: "flex-1 border border-gray-200 rounded-md bg-white",
  resultsHeader: "px-4 py-3 border-b border-gray-200 bg-gray-50",
  resultsTable: "w-full divide-y divide-gray-200",
  resultRow: "hover:bg-gray-50 cursor-pointer",
  resultCell: "px-4 py-3 text-sm text-gray-900",
  
  // Status indicators
  statusIndicator: {
    active: "inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-green-100 text-green-800",
    inactive: "inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-red-100 text-red-800"
  },
  
  // Loading and empty states
  loadingState: "flex items-center justify-center py-12",
  emptyState: "text-center py-12 text-gray-500",
  errorState: "text-center py-12 text-red-500"
};
```

### Filter Component Styling
```typescript
const FilterDropdown: React.FC<FilterDropdownProps> = ({ label, value, options, onChange }) => {
  return (
    <div className={searchStyles.filterSection}>
      <label className={searchStyles.filterTitle}>{label}</label>
      <select
        value={value}
        onChange={(e) => onChange(e.target.value)}
        className={searchStyles.dropdown}
      >
        {options.map(option => (
          <option key={option.value} value={option.value}>
            {option.label}
          </option>
        ))}
      </select>
    </div>
  );
};
```

## Search Functionality Implementation

### Debounced Search Hook
```typescript
const useSearchPanel = (options: SearchOptions) => {
  const [searchState, dispatch] = useReducer(searchReducer, initialSearchState);
  
  const searchQuery = useSearchTerms(
    searchState.searchQuery,
    options,
    500 // 500ms debounce
  );
  
  const handleSearch = useCallback((query: string) => {
    dispatch({ type: 'SET_SEARCH_QUERY', payload: query });
  }, []);
  
  const handleClearSearch = useCallback(() => {
    dispatch({ type: 'CLEAR_SEARCH' });
  }, []);
  
  const addToHistory = useCallback((query: string, results: SearchResult[]) => {
    const historyEntry: HistoryEntry = {
      query,
      timestamp: Date.now(),
      resultCount: results.length,
      filters: searchState.activeFilters
    };
    dispatch({ type: 'ADD_HISTORY_ENTRY', payload: historyEntry });
  }, [searchState.activeFilters]);
  
  useEffect(() => {
    if (searchQuery.data && searchState.searchQuery) {
      addToHistory(searchState.searchQuery, searchQuery.data);
    }
  }, [searchQuery.data, searchState.searchQuery, addToHistory]);
  
  return {
    searchState,
    searchQuery,
    handleSearch,
    handleClearSearch,
    dispatch
  };
};
```

### Search Results Table Component
```typescript
const SearchResultsTable: React.FC<SearchResultsTableProps> = ({ 
  results, 
  isLoading, 
  onConceptSelect,
  groupByConcept 
}) => {
  if (isLoading) {
    return (
      <div className={searchStyles.loadingState}>
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-500"></div>
        <span className="ml-3 text-gray-600">Searching...</span>
      </div>
    );
  }

  if (!results.length) {
    return (
      <div className={searchStyles.emptyState}>
        <p>No results found. Try adjusting your search terms or filters.</p>
      </div>
    );
  }

  return (
    <div className={searchStyles.resultsContainer}>
      <table className={searchStyles.resultsTable}>
        <thead className={searchStyles.resultsHeader}>
          <tr>
            <th className="text-left font-medium">Term</th>
            <th className="text-left font-medium">Concept ID</th>
            <th className="text-left font-medium">Status</th>
            <th className="text-left font-medium">Module</th>
          </tr>
        </thead>
        <tbody className="divide-y divide-gray-200">
          {results.map((result, index) => (
            <tr
              key={`${result.conceptId}-${index}`}
              className={searchStyles.resultRow}
              onClick={() => onConceptSelect(result.conceptId, result.term)}
            >
              <td className={searchStyles.resultCell}>
                <div>
                  <div className="font-medium">{result.term}</div>
                  {result.descriptions && result.descriptions.length > 1 && (
                    <div className="text-xs text-gray-500 mt-1">
                      +{result.descriptions.length - 1} more descriptions
                    </div>
                  )}
                </div>
              </td>
              <td className={searchStyles.resultCell}>
                <code className="text-sm">{result.conceptId}</code>
              </td>
              <td className={searchStyles.resultCell}>
                <span className={result.active 
                  ? searchStyles.statusIndicator.active 
                  : searchStyles.statusIndicator.inactive
                }>
                  {result.active ? 'Active' : 'Inactive'}
                </span>
              </td>
              <td className={searchStyles.resultCell}>
                {result.module}
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
};
```

## History Management System

### History Popover Component
```typescript
const SearchHistoryPopover: React.FC<SearchHistoryPopoverProps> = ({ 
  history, 
  onHistorySelect,
  onClose 
}) => {
  const formatTimeAgo = (timestamp: number) => {
    const now = Date.now();
    const diff = now - timestamp;
    
    if (diff < 60000) {
      return `${Math.round(diff / 1000)} seconds ago`;
    } else if (diff < 3600000) {
      return `${Math.round(diff / 60000)} minutes ago`;
    } else {
      return `${Math.round(diff / 3600000)} hours ago`;
    }
  };

  return (
    <div className="absolute right-0 top-full mt-2 w-80 bg-white rounded-md shadow-lg border border-gray-200 z-50">
      <div className="p-3 border-b border-gray-200">
        <h4 className="text-sm font-medium text-gray-900">Search History</h4>
      </div>
      <div className="max-h-64 overflow-y-auto">
        {history.length === 0 ? (
          <div className="p-4 text-center text-gray-500 text-sm">
            <em>No search terms</em>
          </div>
        ) : (
          <div className="divide-y divide-gray-200">
            {history.slice().reverse().map((entry, index) => (
              <div
                key={index}
                className="p-3 hover:bg-gray-50 cursor-pointer"
                onClick={() => onHistorySelect(entry.query)}
              >
                <div className="text-sm font-medium text-gray-900">
                  {entry.query}
                </div>
                <div className="text-xs text-gray-500 mt-1">
                  {entry.resultCount} results • {formatTimeAgo(entry.timestamp)}
                </div>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
};
```

## Export Functionality Migration

### Export Options Component
```typescript
const ExportOptions: React.FC<ExportOptionsProps> = ({ 
  results, 
  isDisabled,
  onExport 
}) => {
  const [isOpen, setIsOpen] = useState(false);
  
  const handleExport = (type: 'briefcase' | 'briefcaseClean') => {
    onExport(results, type);
    setIsOpen(false);
  };

  return (
    <div className="relative">
      <button
        type="button"
        disabled={isDisabled}
        onClick={() => setIsOpen(!isOpen)}
        className={cn(
          "px-3 py-2 border border-gray-300 rounded-md bg-white text-sm",
          isDisabled 
            ? "text-gray-400 cursor-not-allowed" 
            : "text-gray-700 hover:bg-gray-50"
        )}
      >
        Export results
        <ChevronDownIcon className="ml-2 h-4 w-4" />
      </button>
      
      {isOpen && !isDisabled && (
        <div className="absolute right-0 top-full mt-1 w-56 bg-white rounded-md shadow-lg border border-gray-200 z-50">
          <div className="py-1">
            <button
              onClick={() => handleExport('briefcase')}
              className="block w-full px-4 py-2 text-left text-sm text-gray-700 hover:bg-gray-100"
            >
              Export results to briefcase
            </button>
            <button
              onClick={() => handleExport('briefcaseClean')}
              className="block w-full px-4 py-2 text-left text-sm text-gray-700 hover:bg-gray-100"
            >
              Empty briefcase and export results to it
            </button>
          </div>
        </div>
      )}
    </div>
  );
};
```

## Accessibility Enhancements

### WCAG 2.1 AA Compliance Implementation
```typescript
const SearchInput: React.FC<SearchInputProps> = ({ 
  value, 
  onChange, 
  onClear, 
  isSearching,
  minLength = 3 
}) => {
  const inputRef = useRef<HTMLInputElement>(null);
  
  // Announce search status to screen readers
  const [announcement, setAnnouncement] = useState('');
  
  useEffect(() => {
    if (isSearching) {
      setAnnouncement('Searching...');
    } else if (value.length > 0 && value.length < minLength) {
      setAnnouncement(`Type at least ${minLength} characters`);
    } else {
      setAnnouncement('');
    }
  }, [isSearching, value, minLength]);

  return (
    <div className="relative">
      <label htmlFor="search-input" className="sr-only">
        Search SNOMED CT concepts
      </label>
      <input
        ref={inputRef}
        id="search-input"
        type="search"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Search..."
        autoComplete="off"
        aria-describedby="search-description"
        className={searchStyles.searchInput}
      />
      
      {value && (
        <button
          onClick={onClear}
          aria-label="Clear search"
          className={searchStyles.clearButton}
        >
          <XMarkIcon className="h-5 w-5" />
        </button>
      )}
      
      {/* Screen reader announcements */}
      <div 
        id="search-description"
        className="sr-only"
        aria-live="polite"
        aria-atomic="true"
      >
        {announcement}
      </div>
    </div>
  );
};
```

## Performance Optimizations

### Result Virtualization for Large Datasets
```typescript
import { FixedSizeList as VirtualList } from 'react-window';

const VirtualizedSearchResults: React.FC<VirtualizedSearchResultsProps> = ({ 
  results, 
  onConceptSelect 
}) => {
  const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => {
    const result = results[index];
    
    return (
      <div style={style} className={searchStyles.resultRow}>
        <SearchResultRow 
          result={result} 
          onClick={() => onConceptSelect(result.conceptId, result.term)}
        />
      </div>
    );
  };

  return (
    <VirtualList
      height={400}
      itemCount={results.length}
      itemSize={60}
      className="search-results-list"
    >
      {Row}
    </VirtualList>
  );
};
```

### Memoization Strategy
```typescript
const SearchResultRow = React.memo<SearchResultRowProps>(({ 
  result, 
  onClick 
}) => {
  return (
    <div onClick={onClick} className={searchStyles.resultRow}>
      {/* Row content */}
    </div>
  );
}, (prevProps, nextProps) => {
  return prevProps.result.conceptId === nextProps.result.conceptId;
});
```

## Testing Strategy

### Unit Tests
```typescript
describe('SearchPanel', () => {
  test('debounces search input correctly', async () => {
    const { user } = setup(<SearchPanel options={mockOptions} />);
    const searchInput = screen.getByRole('searchbox');
    
    await user.type(searchInput, 'diabetes');
    
    // Should not search immediately
    expect(screen.queryByText('Searching...')).not.toBeInTheDocument();
    
    // Should search after debounce delay
    await waitFor(() => {
      expect(screen.getByText('Searching...')).toBeInTheDocument();
    }, { timeout: 600 });
  });

  test('filters results by search mode', async () => {
    const { user } = setup(<SearchPanel options={mockOptions} />);
    
    await user.selectOptions(
      screen.getByLabelText('Search Mode'),
      'partialMatching'
    );
    
    expect(screen.getByDisplayValue('Partial matching')).toBeInTheDocument();
  });
});
```

## Migration Timeline

### Phase 1: Core Structure (Week 1)
- [ ] Set up base SearchPanel component with layout
- [ ] Implement SearchInput with debouncing
- [ ] Create FilterOptionsPanel structure
- [ ] Set up basic Tailwind styling system

### Phase 2: Search Functionality (Week 2)
- [ ] Integrate React Query for search API calls
- [ ] Implement search modes and filtering logic
- [ ] Add SearchResultsTable with virtualization
- [ ] Create pagination system

### Phase 3: Advanced Features (Week 3)
- [ ] Implement search history management
- [ ] Add export functionality
- [ ] Create configuration modal
- [ ] Add advanced filter combinations

### Phase 4: Polish & Testing (Week 4)
- [ ] Complete accessibility implementation
- [ ] Add comprehensive test coverage
- [ ] Performance optimization and profiling
- [ ] Documentation and integration testing

## Success Criteria

### Functional Requirements ✓
- [ ] Real-time search with 500ms debounce behavior
- [ ] All search modes (full text, partial, regex) working
- [ ] Complete filter system (status, language, semantic tags)
- [ ] Export functionality to briefcase system
- [ ] Search history with timestamp display

### Performance Requirements ✓
- [ ] <300ms search result display time
- [ ] Smooth scrolling with large result sets (virtualization)
- [ ] No UI blocking during search operations
- [ ] Efficient result caching and invalidation

### Accessibility Requirements ✓
- [ ] Full keyboard navigation support
- [ ] Screen reader compatibility with search status announcements
- [ ] WCAG 2.1 AA color contrast compliance
- [ ] Focus management and visible focus indicators

## Conclusion

The Search Panel migration involves complex real-time search functionality, advanced filtering capabilities, and sophisticated result display mechanisms. The React implementation provides significant improvements in performance, maintainability, and user experience while maintaining complete functional parity with the legacy jQuery implementation. The debounced search, virtualized results, and modern state management will create a more responsive and scalable search experience.