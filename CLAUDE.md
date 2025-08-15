# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- `npm run setup` - Initial setup: installs dependencies, generates Prisma client, and runs database migrations
- `npm run dev` - Start development server with Turbopack on http://localhost:3000
- `npm run dev:daemon` - Start development server in background (logs to logs.txt)
- `npm run build` - Build production application
- `npm run lint` - Run ESLint
- `npm run test` - Run tests with Vitest
- `npm run db:reset` - Reset database and run migrations

## Architecture Overview

UIGen is an AI-powered React component generator built with Next.js 15. The application uses a virtual file system to generate and preview React components without writing files to disk.

### Key Architecture Components

**Main Layout Structure:**
- Split-panel interface with chat on left, preview/code editor on right
- Uses `react-resizable-panels` for resizable layout
- Two main contexts: `FileSystemProvider` and `ChatProvider`

**Virtual File System:**
- `VirtualFileSystem` class (`src/lib/file-system.ts`) manages in-memory file operations
- Files are stored in a tree structure with serialization support
- Supports file operations: create, read, update, delete, rename
- No files are written to disk - everything is virtual

**AI Integration:**
- Uses Vercel AI SDK with Anthropic Claude
- Chat API endpoint at `/api/chat/route.ts` handles streaming responses
- AI has access to custom tools: `str_replace_editor` and `file_manager`
- System prompt in `src/lib/prompts/generation.tsx` guides component generation

**Data Persistence:**
- Prisma with SQLite for user accounts and project storage
- Projects store serialized file system state and chat messages
- Anonymous users can work without accounts (tracked locally)
- Generated Prisma client located in `src/generated/prisma/`

**Component Structure:**
- `MainContent` - Main application layout and state management
- `ChatInterface` - Chat UI with message history and input
- `PreviewFrame` - Live preview of generated React components
- `CodeEditor` - Monaco editor for code editing with syntax highlighting
- `FileTree` - File explorer for the virtual file system

**Preview System:**
- Uses iframe sandboxing for component preview
- Components are transpiled in-browser using Babel standalone
- Hot reload when files change in virtual file system

### Key Files

- `src/app/main-content.tsx` - Main application component with layout
- `src/lib/contexts/file-system-context.tsx` - Virtual file system React context
- `src/lib/contexts/chat-context.tsx` - Chat state management
- `src/app/api/chat/route.ts` - AI chat API with tool integration
- `src/lib/file-system.ts` - Core virtual file system implementation
- `prisma/schema.prisma` - Database schema for users and projects

### Testing

Tests use Vitest with React Testing Library. Test files are located alongside components in `__tests__/` directories.

## Development Best Practices

- Don't write comments so often, only comment complex code
- the data schema is @prisma/schema.prisma