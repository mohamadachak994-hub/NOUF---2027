NOUF 2027 — Live-ready project

The original visual design and section layout are retained. Private Studio is hidden:
tap the NOUF brand five times to open sign-in.

SUPABASE SETUP
1. Create a project at https://supabase.com/dashboard
2. Project Settings → API: copy Project URL and anon/public key.
3. Paste both into supabase-config.js. Never use a service_role key.
4. Supabase → SQL Editor: run all of supabase-setup.sql.
5. Authentication → Users: create your admin email/password.
6. Disable public sign-ups. Keep only trusted admin accounts.

GITHUB PAGES
1. Create a GitHub repository and upload these four files to its root.
2. Settings → Pages → Deploy from a branch → main / root.
3. Wait for the Pages URL.

LIVE FEATURES
Shared settings, letter, quote, music URL and main photo; private email/password studio;
gallery image/video uploads; realtime refresh across open visitors.

IMPORTANT
This package is prepared but is not live yet. It needs your Supabase URL/key and publishing.
The media bucket is public for visitor playback; don't upload private files.
Authenticated users can edit under the included SQL policies, so disable public sign-ups.
Music player accepts a direct audio-file URL. Audio uploads are not connected to the player.
