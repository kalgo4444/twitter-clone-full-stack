# Twitter Clone

A full-stack social platform that recreates the core experience of X/Twitter: sign in, build a profile, follow people, and share short posts.

## Status

Authentication and the main app shell are in place. The home feed is a placeholder while the posting features are being built.

## Features

**Authentication**
- Sign in with email and password, Google, or GitHub
- Two-step account creation: name + email first, then username + password
- Live validation for duplicate emails and usernames, with field-level errors
- Passwords stored as hashes; sessions persist across reloads
- First-time social sign-ins automatically create a local profile

**App shell**
- Responsive sidebar that collapses to icons on small screens
- Navigation for Home, Explore, Notifications, and Profile
- "Who to follow" panel populated from the user directory
- Account menu with profile summary and sign out
- Dark theme by default, with light theme support

**Profiles**
- Public user directory served in configurable pages
- Profile pages addressed by user ID
- Fallbacks for missing usernames or avatars

## Project layout

| Path | Purpose |
| --- | --- |
| `app/` | Pages, route layouts, and HTTP endpoints |
| `components/` | Auth screens, modals, sidebar, shared UI |
| `services/` | Client-side calls to the API |
| `hooks/` | Modal state and data-fetching helpers |
| `lib/` | Session config, validation rules, shared helpers |
| `database/` | User model and connection handling |
| `providers/` | Session and theme context |
| `types/`, `utils/`, `const/` | Shared types, DTOs, and constants |

## Routes

| Route | Description |
| --- | --- |
| `/` | Feed (placeholder) or the sign-in screen when logged out |
| `/explore` | Placeholder |
| `/profile/:id` | Placeholder |
| `/notification/:id` | Placeholder |
| `POST /api/auth/register?step=1` | Validate a new email |
| `POST /api/auth/register?step=2` | Create the account |
| `POST /api/auth/login` | Verify credentials |
| `GET /api/users?limit=n` | List users |

## Roadmap

- Compose, edit, and delete posts
- Home feed with posts from followed users
- Likes, replies, reposts, and bookmarks
- Profile pages with cover and avatar images
- Follow/unfollow and follower counts
- Notifications and search
