# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude AI generates them using tool calls that operate on an **in-memory virtual file system** (no real disk writes). The live preview uses Babel standalone + ESM.sh imports inside a sandboxed iframe.

## Commands

```bash
npm run setup        # Install deps + initialize Prisma DB (first-time setup)
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run test         # Run Vitest tests
npm run lint         # Run ESLint
npm run db:reset     # Reset SQLite database (destructive)
```

To run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

The app requires `ANTHROPIC_API_KEY` in `.env` to use real Claude. Without it, `src/lib/provider.ts` falls back to a `MockLanguageModel` that returns a static example component.

## Architecture

### Request Flow

1. User sends a message → `ChatContext` (`src/lib/contexts/chat-context.tsx`) calls `POST /api/chat`
2. `src/app/api/chat/route.ts` calls `streamText` from Vercel AI SDK with Claude and two tools
3. Claude uses tools to modify the virtual file system:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view, create, and edit files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename and delete files
4. `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) receives updated VFS state
5. `PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) transforms all files via Babel, builds an import map pointing to esm.sh, and writes a new `iframe.srcdoc`
6. For authenticated users, messages and VFS state are persisted to SQLite via Prisma server actions

### Key Modules

| Module | Path | Role |
|--------|------|------|
| VirtualFileSystem | `src/lib/file-system.ts` | In-memory FS; serialized to JSON for DB storage |
| AI Provider | `src/lib/provider.ts` | Returns Claude model or MockLanguageModel |
| JSX Transformer | `src/lib/transform/jsx-transformer.ts` | Babel JSX → JS, import map generation, preview HTML |
| System Prompt | `src/lib/prompts/generation.ts` | Claude instructions; uses Anthropic ephemeral cache |
| Auth | `src/lib/auth.ts` | JWT sessions (httpOnly cookie, 7-day expiry) |
| Server Actions | `src/actions/` | create/get project, wraps Prisma calls |

### UI Layout

Three resizable panels (React Resizable Panels) in `src/app/main-content.tsx`:
- **Left**: `ChatInterface` — message history + input
- **Top-right**: `PreviewFrame` — live iframe preview
- **Bottom-right**: `CodeEditor` (Monaco) + `FileTree`

### Data Models (Prisma / SQLite)

- `User` — email, bcrypt-hashed password
- `Project` — name, messages (JSON array), data (serialized VFS JSON), userId

## Code Style

- Use comments sparingly. Only comment complex code — non-obvious algorithms, subtle invariants, or workarounds. Do not comment self-explanatory code.

## Important Constraints

- **No real file system**: All file operations go through `VirtualFileSystem`. Do not introduce `fs` or other Node file I/O in the component generation path.
- **Prompt caching**: The system prompt in `src/lib/prompts/generation.ts` uses `experimental_providerMetadata` with `anthropic: { cacheControl: { type: "ephemeral" } }`. Preserve this when editing the prompt.
- **Anonymous users**: The app works without authentication; persistence is opt-in. `src/lib/anon-work-tracker.ts` tracks anonymous usage limits.
- **Path alias**: `@/*` maps to `./src/*` (tsconfig.json).
