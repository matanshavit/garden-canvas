# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Garden Canvas** - "grow your ideas"

A high-performance canvas application built with Three.js and React Three Fiber that demonstrates smooth 60+ FPS performance while rendering hundreds of interconnected nodes. The app focuses on visual node management, content embedding, and real-time collaboration.

## Project Structure

```
garden-canvas/
├── packages/
│   ├── frontend/        # React + Three.js app (port 3000)
│   ├── backend/         # Node.js API server (port 3001, future)
│   └── shared/          # Shared TypeScript types and utilities
├── package.json         # Root workspace configuration
└── pnpm-workspace.yaml  # pnpm workspace setup
```

## Tech Stack

- **Frontend**: React + TypeScript + Vite (port 3000)
- **3D Graphics**: Three.js + React Three Fiber (@react-three/fiber)
- **State Management**: Zustand
- **Package Manager**: pnpm (workspace setup)
- **Backend**: Node.js + TypeScript (port 3001, future)
- **Shared**: Common types and utilities
- **Storage**: LocalStorage → Database + Real-time (future)

## Development Commands

Run all commands from the root directory:

```bash
# Install all workspace dependencies
pnpm install

# Start frontend development server
pnpm dev

# Start backend server (future)
pnpm dev:backend

# Build all packages
pnpm build

# Build specific package
pnpm build:frontend
pnpm build:backend

# Run linting across workspace
pnpm lint

# Run type checking across workspace
pnpm typecheck

# Run tests across workspace
pnpm test
```

## Core Architecture

### Performance-First Design
- **FPS Monitoring**: Built-in performance monitor that tracks and reports FPS
- **Optimization**: Designed for hundreds of nodes with smooth interactions
- **Rendering**: Three.js scene management with React Three Fiber integration

### State Management (Zustand)
- **Nodes Store**: Node positions, content, visibility, z-index management
- **Canvas Store**: Pan, zoom, viewport state
- **Performance Store**: FPS tracking, performance metrics
- **Connection Store**: Node relationships and edge rendering

### Node System
- **Draggable Nodes**: Click and drag with automatic z-index promotion
- **Content Types**: Text, images, videos, embedded previews (Wikipedia, YouTube)
- **Connections**: Visual links between nodes with performance-optimized rendering

### Canvas Interactions
- **Pan & Zoom**: Smooth camera controls
- **Node Dragging**: Drag nodes with front-layer promotion
- **Multi-selection**: Future feature for bulk operations

## Key Components Structure

```
packages/
├── frontend/src/
│   ├── components/
│   │   ├── Canvas/      # Three.js canvas and camera controls
│   │   ├── Node/        # Node rendering and interaction logic
│   │   ├── Connection/  # Edge/connection rendering
│   │   └── Performance/ # FPS monitor and performance UI
│   ├── stores/          # Zustand stores for state management
│   ├── hooks/           # Custom React hooks
│   └── utils/           # Performance utilities and helpers
├── backend/src/         # API routes and server logic (future)
└── shared/src/
    ├── types/           # Shared TypeScript interfaces
    └── utils/           # Common utilities
```

## Development Workflow

### Performance Requirements
- Target 60+ FPS with hundreds of nodes
- Real-time FPS monitoring and reporting
- Optimize Three.js render loops and React reconciliation

### Node Management
- Each node has unique ID, position (x, y, z), content, and metadata
- Dragging promotes node to front via z-index management
- Content loading should be lazy and performance-aware

### Future Architecture
- Backend API for node persistence and real-time sync
- WebSocket integration for collaborative editing
- Database schema for nodes, connections, and user sessions

## Code Quality Standards

- Full TypeScript coverage with strict mode
- Performance-conscious React patterns (memo, useMemo, useCallback)
- Three.js best practices for scene optimization
- Clean component separation between UI and 3D logic

## Testing Strategy

- Performance benchmarks for FPS under load
- Unit tests for state management and utilities
- Integration tests for canvas interactions
- E2E tests for core user workflows

## Commit Message Standards

When Claude generates or assists with code, use conventional commit format with Claude attribution:

```
<type>(<scope>): <description>

<body>

🤖 Generated with [Claude Code](https://claude.ai/code)

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Common types**: feat, fix, refactor, perf, docs, test, chore

**Examples**:
- `feat(canvas): add node dragging with z-index promotion`
- `perf(rendering): optimize Three.js scene updates for 60+ FPS`
- `docs: add project setup and architecture guidelines`