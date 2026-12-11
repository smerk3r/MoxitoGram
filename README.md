# Moxito

**Moxito** is an independent web-messenger project. This repository previously contained a Windows Unigram/Telegram client codebase; that legacy source is retained and has not been deleted. The new Moxito web app is served from the repository root.

## Included
- Telegram-inspired interface with glass panels and responsive layout.
- Local demo chats, groups, channels, profiles, search, reactions and gift picker.
- NFT gallery with sample CryptoPunks artwork; gallery images do not imply ownership.
- Supabase connection settings and PostgreSQL starter schema with row-level security.
- GitHub Actions workflow for GitHub Pages.

## Run
Open index.html in a modern browser or serve the repository root with a static web server.

## Supabase setup
1. Create a Supabase project.
2. Run supabase/schema.sql in the SQL Editor.
3. In Moxito Settings, enter the project URL and public anon/publishable key.
4. Never put a service_role key in browser code.

The app starts in local demo mode. Production multi-user messaging, authentication, uploads, moderation and WebRTC calls need further backend integration. The admin panel is a demo interface, not a production security boundary. Supabase is PostgreSQL; a separately hosted PostgreSQL database should be accessed through a trusted API, never directly from browser code.

Review LICENSE and upstream notices before redistributing legacy components.

Moxito · independent community project
