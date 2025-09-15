---
created: 2025-09-15T21:03:52Z
last_updated: 2025-09-15T21:03:52Z
version: 1.0
author: Claude Code PM System
---

# Project Structure

## Directory Organization

```
ccpm-test/
├── .claude/                    # Claude Code PM system files
│   ├── agents/                 # Agent configurations
│   ├── commands/               # Custom commands
│   ├── context/               # Project context documentation
│   ├── epics/                 # Epic documentation
│   ├── prds/                  # Product Requirements Documents
│   ├── rules/                 # Project rules and guidelines
│   ├── scripts/               # Automation scripts
│   ├── CLAUDE.md              # Main project instructions
│   └── settings.local.json    # Local settings
├── CLAUDE.md                  # Project-specific instructions
├── Design.jpg                 # UI/UX design reference
└── [future files]             # HTML/CSS/JS files to be created
```

## Key Directories

### `.claude/` - Project Management System
- **Purpose**: Contains all Claude Code PM system files
- **Structure**: Organized into specialized subdirectories
- **Key Files**:
  - `CLAUDE.md`: Main project configuration
  - `context/`: Living documentation
  - `scripts/`: Automation utilities

### Root Directory
- **Current Files**: Minimal structure with design reference
- **Planned Files**: Single HTML file with embedded CSS/JS
- **Organization**: Simple flat structure for this single-page application

## File Naming Patterns

### Current Pattern
- Configuration files: `CLAUDE.md`
- Design references: `Design.jpg`
- Context files: `*.md` in `.claude/context/`

### Planned Pattern (based on requirements)
- Main application: `index.html` (single file)
- Embedded styling and scripting within HTML
- No external dependencies or modules

## Module Organization

### Current State
- No modules yet - project in initial setup phase
- Claude Code PM system fully organized and functional

### Planned Organization
- Single-file application with embedded:
  - HTML structure
  - CSS styling
  - JavaScript functionality
- No external modules or libraries
- Self-contained implementation

## Architecture Notes

### Design Approach
- Single page application (SPA) approach
- Embedded CSS and JavaScript for simplicity
- No build process or compilation required
- Direct browser execution

### File Dependencies
- Minimal external dependencies
- Google Calendar API integration required
- Pure web technologies (HTML/CSS/JavaScript)