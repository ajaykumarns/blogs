# Obsidian-Style Notes App - Project Plan

## Overview

Cross-platform markdown-based notes application with web (Next.js) and mobile (React Native/Expo) clients, using PostgreSQL via Supabase for cloud storage, and AI assistant workspace access.

---

## Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                 │
│  ┌───────────────┐          ┌─────────────────┐              │
│  │  Next.js Web  │          │ React Native    │              │
│  │  (Tailwind)   │          │ (Expo) Mobile   │              │
│  └───────┬───────┘          └────────┬────────┘              │
└──────────┼──────────────────────────────┼──────────────────────┘
           │                              │
           └──────────────┬───────────────┘
                          │
┌─────────────────────────▼─────────────────────────────────────┐
│                    BACKEND (Next.js API)                       │
│  ┌────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│  │   Auth     │  │   Notes     │  │   AI Workspace      │    │
│  │ (NextAuth) │  │   CRUD      │  │   (Full Access)     │    │
│  └─────┬──────┘  └──────┬──────┘  └──────────┬──────────┘    │
└────────┼────────────────┼─────────────────────┼────────────────┘
         │                │                     │
         └──────────────┬─┴─────────────────────┘
                        │
           ┌────────────▼────────────┐
           │     PostgreSQL          │
           │     (Supabase)          │
           │  - Users                │
           │  - Folders              │
           │  - Notes                │
           │  - Workspaces           │
           └─────────────────────────┘
```

### Technology Stack

| Layer          | Technology                          | Purpose                              |
|----------------|-------------------------------------|--------------------------------------|
| **Frontend**   | Next.js 14+ (App Router)            | SSR/SSG, routing, API routes         |
|                | TypeScript                          | Type safety                          |
|                | Tailwind CSS + shadcn/ui            | Styling & components                 |
|                | React Markdown / MDXEditor          | Markdown editing                     |
| **Mobile**     | Expo (React Native)                 | Cross-platform mobile app            |
|                | React Native Paper / Tamagui        | Mobile UI components                 |
|                | Expo Router                         | Mobile navigation                    |
| **Backend**    | Next.js API Routes                  | REST endpoints                       |
|                | Prisma ORM                          | Database operations                  |
| **Auth**       | NextAuth.js                         | Authentication                       |
|                | Magic Link (email)                  | Passwordless auth                    |
| **Database**   | PostgreSQL (Supabase)               | Primary data store                   |
| **Deployment** | Vercel (Web)                        | Web hosting                          |
|                | Supabase (Database)                 | Managed PostgreSQL                   |

---

## MVP Features

### Phase 1 - Foundation

1. **User Authentication**
   - Email magic link authentication via NextAuth
   - Session management (JWT)
   - Protected routes

2. **Folder Management**
   - Create, rename, delete folders
   - Nested folder support (tree structure)
   - Folder navigation sidebar

3. **Note CRUD Operations**
   - Create notes within folders
   - Markdown editor with live preview
   - Save/autosave functionality
   - Delete notes

### Phase 2 - Core Features

4. **Markdown Support**
   - Full Markdown syntax support
   - Code highlighting
   - Tables, lists, links
   - Keyboard shortcuts

5. **Search & Filter**
   - Full-text search across notes
   - Search by folder
   - Recent notes list

6. **AI Workspace**
   - One shared workspace per user
   - Full CRUD access for AI assistant
   - Permission model (owner + AI role)

### Phase 3 - Polish

7. **Note Metadata**
   - Creation/update timestamps
   - Tags support
   - Favorites/pinning

8. **Mobile App (Core)**
   - Expo setup with TypeScript
   - Note viewing and editing
   - Folder navigation
   - Sync with web app

### Future (Phase 2+)
- Image/file attachments
- Real-time collaboration
- Export functionality
- Offline support

---

## Data Model

### Entity Relationship Diagram

Users ──┬──< Workspace_Members >── Workspaces
        │                                 │
        │                                 └──< Folders ──< Folders (self-ref)
        │                                              │
        └──────────────────────────────────────────────┴──< Notes

### Database Schema (PostgreSQL)

```sql
-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    avatar_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Workspaces
CREATE TABLE workspaces (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL DEFAULT 'My Workspace',
    owner_id UUID REFERENCES users(id) ON DELETE CASCADE,
    is_ai_accessible BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Workspace Members
CREATE TABLE workspace_members (
    workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(50) DEFAULT 'member', -- owner, member, ai_assistant
    PRIMARY KEY (workspace_id, user_id)
);

-- Folders
CREATE TABLE folders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
    parent_id UUID REFERENCES folders(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    path VARCHAR(1000), -- materialized path for efficient queries
    position INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT unique_folder_name_parent UNIQUE (workspace_id, parent_id, name)
);

-- Notes
CREATE TABLE notes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    folder_id UUID REFERENCES folders(id) ON DELETE CASCADE,
    title VARCHAR(500) NOT NULL,
    content TEXT NOT NULL,
    content_html TEXT, -- rendered HTML cache
    tags TEXT[], -- array of tags
    is_favorite BOOLEAN DEFAULT false,
    metadata JSONB DEFAULT '{}', -- flexible key-value store
    position INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    last_edited_by UUID REFERENCES users(id)
);

-- Sessions (NextAuth)
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_token VARCHAR(255) UNIQUE NOT NULL,
    expires TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Verification Tokens (magic links)
CREATE TABLE verification_tokens (
    identifier VARCHAR(255) NOT NULL,
    token VARCHAR(255) UNIQUE NOT NULL,
    expires TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (identifier, token)
);

-- Indexes
CREATE INDEX idx_folders_workspace ON folders(workspace_id);
CREATE INDEX idx_folders_parent ON folders(parent_id);
CREATE INDEX idx_notes_folder ON notes(folder_id);
CREATE INDEX idx_notes_tags ON notes USING GIN(tags);
CREATE INDEX idx_notes_content ON notes USING GIN(to_tsvector('english', content));
CREATE INDEX idx_notes_updated ON notes(updated_at DESC);
```

---

## API Design

### Authentication (`/api/auth/*`)

| Method | Endpoint              | Description                |
|--------|-----------------------|----------------------------|
| POST   | `/api/auth/signin`    | Initiate magic link login  |
| POST   | `/api/auth/verify`    | Verify magic link token    |
| POST   | `/api/auth/signout`   | Sign out user              |
| GET    | `/api/auth/session`   | Get current session        |

### Folders (`/api/folders/*`)

| Method | Endpoint                    | Description                    |
|--------|-----------------------------|--------------------------------|
| GET    | `/api/folders`              | List all folders (tree)        |
| POST   | `/api/folders`              | Create folder                  |
| GET    | `/api/folders/:id`          | Get folder details             |
| PATCH  | `/api/folders/:id`          | Update folder                  |
| DELETE | `/api/folders/:id`          | Delete folder                  |
| POST   | `/api/folders/:id/move`     | Move folder to new parent      |

### Notes (`/api/notes/*`)

| Method | Endpoint                    | Description                    |
|--------|-----------------------------|--------------------------------|
| GET    | `/api/notes`                | List notes (with pagination)   |
| POST   | `/api/notes`                | Create note                    |
| GET    | `/api/notes/:id`            | Get note content               |
| PATCH  | `/api/notes/:id`            | Update note                    |
| DELETE | `/api/notes/:id`            | Delete note                    |
| POST   | `/api/notes/:id/move`       | Move note to different folder  |
| POST   | `/api/notes/:id/favorite`   | Toggle favorite status         |

### Search (`/api/search/*`)

| Method | Endpoint                    | Description                    |
|--------|-----------------------------|--------------------------------|
| GET    | `/api/search`               | Search notes by query          |
| GET    | `/api/search/suggestions`   | Get search suggestions          |

### AI Workspace (`/api/ai/*`)

| Method | Endpoint                    | Description                    |
|--------|-----------------------------|--------------------------------|
| GET    | `/api/ai/workspace`         | Get AI-accessible workspace    |
| GET    | `/api/ai/folders`           | List folders in AI workspace   |
| GET    | `/api/ai/notes`             | List notes in AI workspace     |
| POST   | `/api/ai/notes`             | Create note as AI              |
| GET    | `/api/ai/notes/:id`         | Get note content               |
| PATCH  | `/api/ai/notes/:id`         | Update note as AI              |
| DELETE | `/api/ai/notes/:id`         | Delete note as AI              |

---

## Development Phases

### Phase 1 | Project Setup & Authentication (Week 1)

**Tasks:**
1. Initialize Next.js project with TypeScript
2. Configure Tailwind CSS + shadcn/ui
3. Set up Prisma with PostgreSQL (Supabase)
4. Configure NextAuth with magic link provider
5. Create database schema (migrations)
6. Build authentication pages (login, verify)
7. Set up protected route middleware

**Deliverables:**
- Working auth flow with magic links
- Database migrations
- User session management

### Phase 2 | Folder System (Week 1-2)

**Tasks:**
1. Design folder tree data structure
2. Build sidebar navigation component
3. Implement folder CRUD API
4. Create folder context menu (create, rename, delete)
5. Add drag-and-drop folder reordering
6. Implement materialized path for nested folder queries

**Deliverables:**
- Functional folder tree
- Folder management UI

### Phase 3 | Note Editor (Week 2)

**Tasks:**
1. Integrate MDXEditor
2. Build note list view
3. Create note detail page
4. Implement autosave mechanism
5. Add note creation/deletion flows
6. Markdown toolbar and shortcuts

**Deliverables:**
- Working markdown editor
- Note CRUD functionality

### Phase 4 | Search & Discovery (Week 2-3)

**Tasks:**
1. Implement full-text search with PostgreSQL
2. Build search UI component
3. Add recent notes section
4. Implement tag system
5. Filter by folder/favorites

**Deliverables:**
- Search functionality
- Quick note access

### Phase 5 | AI Workspace (Week 3)

**Tasks:**
1. Create AI workspace model/permissions
2. Build shared workspace concept
3. Create AI-dedicated API endpoints (full CRUD)
4. Document AI integration API
5. Add workspace permission controls

**Deliverables:**
- AI-accessible workspace with full CRUD
- API documentation for AI integration

### Phase 6 | Mobile App (Week 3-4)

**Tasks:**
1. Initialize Expo app with TypeScript
2. Set up Expo Router navigation
3. Share types/utilities with web app
4. Build mobile folder navigation
5. Implement mobile note editor
6. Integrate authentication
7. Connect to backend API

**Deliverables:**
- Basic mobile app
- Core note viewing/editing

### Phase 7 | Polish & Deploy (Week 4)

**Tasks:**
1. Performance optimization
2. Error handling & edge cases
3. Loading states & skeletons
4. Mobile responsiveness
5. Deploy to Vercel (web)
6. Connect Supabase database
7. Set up CI/CD pipeline

**Deliverables:**
- Production deployment
- Documentation

---

## Project Structure

```
obsidian-replica/
├── apps/
│   ├── web/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── (auth)/
│   │   │   │   │   ├── login/page.tsx
│   │   │   │   │   └── verify/page.tsx
│   │   │   │   ├── (app)/
│   │   │   │   │   ├── layout.tsx
│   │   │   │   │   ├── page.tsx           # Dashboard
│   │   │   │   │   ├── folders/[id]/page.tsx
│   │   │   │   │   └── notes/[id]/page.tsx
│   │   │   │   ├── api/
│   │   │   │   │   ├── auth/[...nextauth]/route.ts
│   │   │   │   │   ├── folders/route.ts
│   │   │   │   │   ├── notes/route.ts
│   │   │   │   │   ├── search/route.ts
│   │   │   │   │   └── ai/route.ts
│   │   │   │   ├── layout.tsx
│   │   │   │   └── globals.css
│   │   │   ├── components/
│   │   │   │   ├── ui/                    # shadcn components
│   │   │   │   ├── editor/
│   │   │   │   │   └── MarkdownEditor.tsx
│   │   │   │   ├── folders/
│   │   │   │   │   ├── FolderTree.tsx
│   │   │   │   │   └── FolderItem.tsx
│   │   │   │   └── notes/
│   │   │   │       ├── NoteList.tsx
│   │   │   │       └── NoteCard.tsx
│   │   │   ├── lib/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── db.ts
│   │   │   │   └── utils.ts
│   │   │   └── types/
│   │   │       └── index.ts
│   │   ├── prisma/
│   │   │   └── schema.prisma
│   │   ├── package.json
│   │   └── tailwind.config.ts
│   └── mobile/
│       ├── app/
│       │   ├── (tabs)/
│       │   │   ├── index.tsx
│       │   │   ├── notes.tsx
│       │   │   └── settings.tsx
│       │   ├── _layout.tsx
│       │   └── notes/[id].tsx
│       ├── src/
│       │   ├── components/
│       │   ├── lib/
│       │   └── types/
│       ├── package.json
│       └── app.json
├── packages/
│   └── shared/
│       ├── src/
│       │   ├── types/
│       │   │   ├── user.ts
│       │   │   ├── folder.ts
│       │   │   └── note.ts
│       │   └── utils/
│       └── package.json
├── package.json
├── turbo.json
└── README.md
```

---

## Key Decisions

| Decision | Rationale | Trade-off |
|----------|-----------|-----------|
| Monorepo (Turborepo) | Code sharing between web/mobile | More initial setup |
| Materialized path for folders | Fast tree queries | Slight write overhead |
| Online-first (no offline) | Faster MVP development | Requires connectivity |
| Next.js API routes | Simple deployment, Vercel-optimized | May need migration at scale |
| One AI workspace per user | Simple permissions model | Less flexibility for teams |
| Simple save/load sync | No conflict resolution complexity | No real-time collaboration |

---

## Getting Started Commands

```bash
# Initialize Next.js app
npx create-next-app@latest obsidian-replica --typescript --tailwind --app

# Setup Prisma
cd obsidian-replica
npx prisma init
npm install @prisma/client

# Setup NextAuth
npm install next-auth @auth/prisma-adapter

# Setup Turborepo (monorepo)
npm install turbo -D

# Setup Expo (mobile)
npx create-expo-app mobile --template expo-template-blank-typescript
```

---

## Timeline Summary

| Phase | Duration | Focus |
|-------|----------|-------|
| Phase 1 | Week 1 | Project setup + Auth |
| Phase 2 | Week 1-2 | Folder system |
| Phase 3 | Week 2 | Note editor |
| Phase 4 | Week 2-3 | Search & discovery |
| Phase 5 | Week 3 | AI workspace |
| Phase 6 | Week 3-4 | Mobile app |
| Phase 7 | Week 4 | Polish & deploy |

**Total MVP: ~4 weeks**
