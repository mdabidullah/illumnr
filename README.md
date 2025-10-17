# Illumnr

> A personal knowledge management system with time-travel debugging

**Illumnr** is a visual thinking tool built on an infinite canvas. Organize ideas, research papers, videos, and other knowledge artifacts spatially, with the power of time-travel debugging and hot module replacement for an incredible development experience.

![Version](https://img.shields.io/badge/version-0.0.0-blue)
![React](https://img.shields.io/badge/React-19-61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6)
![Redux](https://img.shields.io/badge/Redux_Toolkit-2.9-764abc)

## ✨ Features

- 🎨 **Infinite Canvas** - Built on tldraw for smooth, infinite workspace
- 🧠 **Multiple Node Types** - Ideas, papers, videos, images, and notes
- 🔗 **Visual Connections** - Link related concepts with typed edges
- ⏱️ **Time-Travel Debugging** - Step backward and forward through your app's history
- 🔥 **Hot Module Replacement** - Code changes without losing state
- ✅ **Test-Driven Development** - Comprehensive test suite with Vitest
- 🎯 **Programming in the Debugger** - Build features into a running program

## 🚀 Quick Start

```bash
# Install dependencies
yarn install

# Start development server
yarn dev

# Run tests in watch mode
yarn test
```

Then open `http://localhost:5173` and install [Redux DevTools](https://github.com/reduxjs/redux-devtools) for time-travel debugging!

See [SETUP.md](./SETUP.md) for detailed setup instructions.

## 📖 Documentation

- **[SETUP.md](./SETUP.md)** - Installation and verification steps
- **[docs/overview.md](./docs/overview.md)** - Project overview and philosophy
- **[docs/architecture.md](./docs/architecture.md)** - Technical architecture details
- **[docs/getting-started.md](./docs/getting-started.md)** - Development workflows and techniques
- **[docs/roadmap.md](./docs/roadmap.md)** - Future plans and features

## 🛠️ Tech Stack

- **[React 19](https://react.dev)** - UI framework
- **[TypeScript](https://www.typescriptlang.org/)** - Type safety
- **[Redux Toolkit](https://redux-toolkit.js.org/)** - State management with DevTools
- **[tldraw](https://tldraw.dev)** - Infinite canvas engine
- **[Vitest](https://vitest.dev/)** - Fast, modern test runner
- **[Vite](https://vitejs.dev/)** - Lightning-fast build tool with HMR

## 🎯 Development Philosophy

### Programming in the Debugger

Illumnr embraces "programming in the debugger" - a workflow where code editing and execution are intertwined:

1. Start the dev server
2. Build up complex application state
3. Make code changes that apply instantly via HMR
4. Use time-travel to test different scenarios
5. Never lose your work

Inspired by:

- Lisp/Smalltalk REPL-driven development
- [Elm's time-traveling debugger](https://elm-lang.org/news/the-perfect-bug-report)
- [Will Crichton's "Programming in the Debugger"](https://willcrichton.net/notes/programming-in-the-debugger/)

### Time-Travel Debugging

Every interaction is recorded as a Redux action. Redux DevTools lets you:

- See every action that was dispatched
- Jump to any point in time
- Export/import states for debugging
- Replay action sequences

### Test-Driven Development

Write tests first, get instant feedback, refactor with confidence:

```bash
yarn test  # Watch mode - tests re-run on changes
```

## 📁 Project Structure

```
src/
├── app/                 # Redux store configuration
│   ├── store.ts        # Store with HMR support
│   └── hooks.ts        # Typed Redux hooks
├── features/           # Feature slices
│   ├── nodes/          # Node management
│   ├── edges/          # Edge connections
│   ├── canvas/         # Canvas state
│   └── ui/             # UI state
├── types/              # TypeScript types
└── test/               # Test setup

docs/                   # Documentation
```

## 🧪 Testing

```bash
yarn test              # Run tests in watch mode
yarn test:ui           # Open Vitest UI
yarn test:coverage     # Generate coverage report
```

All features have comprehensive test coverage with unit and integration tests.

## 🎨 Usage Example

```typescript
// Create an idea node
dispatch(
  createNode({
    type: "idea",
    title: "Time-Travel Debugging",
    content: "Every action is recorded...",
    tags: ["development", "debugging"],
    position: { x: 100, y: 100 },
    size: { width: 300, height: 200 },
  })
);

// Connect two nodes
dispatch(
  createEdge({
    source: nodeId1,
    target: nodeId2,
    type: "inspired",
    label: "This inspired that",
  })
);

// Time-travel through Redux DevTools!
```

## 🔧 Available Scripts

| Command              | Description               |
| -------------------- | ------------------------- |
| `yarn dev`           | Start dev server with HMR |
| `yarn build`         | Production build          |
| `yarn preview`       | Preview production build  |
| `yarn test`          | Run tests in watch mode   |
| `yarn test:ui`       | Open Vitest UI            |
| `yarn test:coverage` | Generate coverage report  |
| `yarn lint`          | Run ESLint                |
| `yarn lint:fix`      | Auto-fix linting issues   |
| `yarn type-check`    | TypeScript type checking  |

## 🗺️ Roadmap

- [ ] Image and Note node types
- [ ] Visual edge rendering with arrows
- [ ] Drag-and-drop integration
- [ ] Undo/Redo system
- [ ] Export/import graph data
- [ ] Search functionality
- [ ] Keyboard shortcuts
- [ ] Dark mode
- [ ] Collaboration features

See [docs/roadmap.md](./docs/roadmap.md) for detailed plans.

## 📝 License

MIT

## 🤝 Contributing

This is a personal project, but feel free to fork and adapt for your own use!

## 💡 Inspiration

- [Elm Architecture](https://guide.elm-lang.org/architecture/) - Predictable state management
- [Redux DevTools](https://github.com/reduxjs/redux-devtools) - Time-travel debugging
- [tldraw](https://tldraw.dev) - Infinite canvas inspiration
- [Obsidian](https://obsidian.md) - Knowledge management UX
- [Will Crichton's Blog](https://willcrichton.net/notes/programming-in-the-debugger/) - Programming in the debugger

---

Built with ❤️ using React, Redux, and tldraw
