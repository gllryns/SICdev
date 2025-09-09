# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SNOMED Interaction Components is a JavaScript library providing widgets for SNOMED CT navigation and search functionality. The project creates reusable UI components that integrate with IHTSDO Snapshot Backend Servers to provide terminology services.

## Build System

This project uses Grunt.js as its build system:

- **Build**: `grunt` (default task creates distribution files)
- **Clean**: Grunt clean task removes `dist/` and `views/compiled/` directories
- **Test**: No automated tests configured (package.json shows "Error: no test specified")

## Architecture

### Core Components
- **Taxonomy Panel**: Tree view of SNOMED CT content with selectable logic views
- **Search Panel**: Multiple search modes with filters for SNOMED CT content
- **Concept Details**: Complete concept data display with navigation and diagrams
- **Refset Panel**: Reference Sets listing and management

### File Structure
- `js/`: Core JavaScript modules including plugins (batchQueries, gciPlugin, dlQuery, rvfPlugin, favoritesPlugin, etc.)
- `views/`: Handlebars templates organized by component (batchQueries, classification, etc.)
- `css/`: Stylesheets for component styling
- `external-libs/`: Third-party dependencies including CodeMirror
- `bower_components/`: Bower-managed dependencies (Bootstrap, DataTables, Morris.js, etc.)

### Dependencies
- jQuery 2.1.x (required)
- Bootstrap 3.x (required)
- Handlebars for templating
- Various plugins: DataTables, Morris.js, Flot, MetisMenu

### Distribution
Grunt build creates:
- `dist/js/snomed-interaction-components-{version}.js` (and .min.js)
- `dist/css/snomed-interaction-components-{version}.css` (and .min.css)

### Component Integration
Components are instantiated via JavaScript constructors:
```javascript
var tpt = new taxonomyPanel(element, conceptId, options);
var spa = new searchPanel(element, options);
var ref = new refsetPanel(element, options);
var cdp = new conceptDetails(element, conceptId, options);
```

All components require an `options` object for backend server configuration and preferences.