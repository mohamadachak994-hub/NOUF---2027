NOUF 2027 — Enhanced Edition
============================

This is the enhanced NOUF 2027 website project.

Highlights:
- Editorial paper letter with opening animation, scrollable reading area and reading progress.
- Full-screen memory viewer for photos and videos, with previous/next navigation.
- Animated gallery cards and photo/video labels.
- Private Studio supports multiple photo/video uploads, music uploads/direct audio URLs, captions and main photo changes.
- Cloud media cards show a delete control while an admin session is active.
- Simplified mobile navigation (removed the far-right settings control).

Deployment:
1. Keep index.html, supabase-config.js and supabase-setup.sql together.
2. Configure Supabase URL and anon key in supabase-config.js.
3. Run the SQL setup in Supabase SQL Editor and configure Storage bucket/policies as described in the SQL.
4. Publish the folder using GitHub Pages.

Music:
Use an audio file URL that the browser can access directly. For GitHub, use a raw file URL, not a repository page URL.

Note:
Cloud uploads, live sync and delete operations require a correctly configured Supabase project and its policies.
