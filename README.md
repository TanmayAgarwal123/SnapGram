# SnapGram

A social media web app in the style of Instagram: sign up, share photo posts with captions, locations and tags, explore and search what others post, like and save posts, and manage your profile. Built with React and TypeScript on an Appwrite backend.

## Features

- Email sign-up and sign-in, with a persistent session
- Home feed of recent posts
- Create, edit and delete posts with drag-and-drop image upload
- Like posts and save them to a personal collection
- Explore page with infinite scrolling and debounced search
- Post detail pages
- User profiles, a liked-posts tab, and profile editing with photo upload
- People directory (all users)
- Responsive layout: left sidebar on desktop, top bar and bottom bar on mobile
- Form validation with Zod, error boundary, loading states

## Tech stack

| Area | Choice |
|---|---|
| UI | React 19, TypeScript, Tailwind CSS, shadcn/ui-style components, lucide-react icons, Motion |
| Routing | React Router |
| Server state | TanStack Query (queries, mutations, infinite queries, cache keys) |
| Forms | React Hook Form + Zod |
| Backend | Appwrite: authentication, database, file storage |
| Build and tests | Vite 8, Vitest, ESLint, Prettier |
| Hosting | Netlify (`netlify.toml` with SPA fallback) |

## Architecture

```
src/
  _auth/                 AuthLayout and the sign-in / sign-up forms
  _root/                 RootLayout and the signed-in pages
    pages/               Home, Explore, Saved, LikedPosts, AllUsers, CreatePost,
                         EditPost, PostDetails, Profile, UpdateProfile
  components/
    forms/PostForm.tsx   shared create / edit form
    shared/              PostCard, PostStats, GridPostList, FileUploader, sidebars, bars, ...
  context/AuthContext.tsx   current user and auth state
  lib/
    appwrite/config.ts   Appwrite client, built from environment variables
    appwrite/api.ts      every backend call (accounts, posts, files, likes, saves, users)
    appwrite/errors.ts   turns Appwrite errors into readable messages
    react-query/         query provider, query keys, queries and mutations
    validation/          Zod schemas
  hooks/useDebounce.ts
  types/
```

Components never call Appwrite directly. They use hooks from `lib/react-query/queriesAndMutations.ts`, which wrap the functions in `lib/appwrite/api.ts` (for example `createPost`, `likePost`, `savePost`, `searchPosts`, `getInfinitePosts`, `updateUser`). Mutations invalidate the relevant query keys so the feed, post and profile views refresh on their own.

## Routes

| Path | Page |
|---|---|
| `/sign-in`, `/sign-up` | Authentication |
| `/` | Home feed |
| `/explore` | Explore and search |
| `/saved`, `/liked` | Saved and liked posts |
| `/all-users` | People |
| `/create-post`, `/update-post/:id` | Post editor |
| `/posts/:id` | Post details |
| `/profile/:id/*`, `/update-profile/:id` | Profile and profile editor |

## Getting started

Requires Node 20.19+ or 22.12+ (Vite 8).

```bash
git clone https://github.com/TanmayAgarwal123/SnapGram.git
cd SnapGram
npm install
cp .env.example .env
npm run dev
```

### Appwrite set-up

Create a project at https://cloud.appwrite.io with a database, a storage bucket, and collections for users, posts and saves. Then fill in `.env`:

| Variable | Value |
|---|---|
| `VITE_APPWRITE_URL` | Appwrite API endpoint |
| `VITE_APPWRITE_PROJECT_ID` | Project ID |
| `VITE_APPWRITE_DATABASE_ID` | Database ID |
| `VITE_APPWRITE_STORAGE_ID` | Storage bucket ID |
| `VITE_APPWRITE_USER_COLLECTION_ID` | Users collection |
| `VITE_APPWRITE_POST_COLLECTION_ID` | Posts collection |
| `VITE_APPWRITE_SAVES_COLLECTION_ID` | Saves collection |
| `VITE_APPWRITE_COMMENTS_COLLECTION_ID`, `VITE_APPWRITE_FOLLOWS_COLLECTION_ID`, `VITE_APPWRITE_NOTIFICATIONS_COLLECTION_ID` | Optional collections for the newer social features; the app runs without them |

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Serve the production build |
| `npm run typecheck` | TypeScript only |
| `npm run lint` | ESLint |
| `npm run format` / `format:check` | Prettier |
| `npm test` / `test:watch` / `test:coverage` | Vitest |

## Deployment

`netlify.toml` builds with `npm run build`, publishes `dist/`, pins Node 22, and redirects all routes to `index.html` so client-side routing works. Set the same `VITE_APPWRITE_*` variables in the Netlify site settings, and add the site's domain as a web platform in your Appwrite project.

## License

See [LICENSE](LICENSE).
