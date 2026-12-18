Season 2 video files for the mosalsalat app.

Publish this directory as a GitHub Pages site under the quietgrove-4821 account,
as a NEW repository (suggested name: media-s2-3f8d21), with the files at the repo
root. That gives the base URL:

  https://quietgrove-4821.github.io/media-s2-3f8d21/

Important: project Pages sites under the same account share the origin
quietgrove-4821.github.io, so these files stay same-origin with the app at
/media-assets-3f8d21/app/ and with the season 1 videos. That keeps the
DownloadManager handoff working and means no CORS is involved.

Do not rename the files: the app's cache keys and library.json entries use these
exact names (s02e01.mp4 ... s02e26.mp4).

MANIFEST.json lists per episode: number, filename, byte size, duration, sha256.
