# YelagaTV trailer relay

A static page that lets the packaged TV app play YouTube trailers. The TV app
runs from `file://`, which YouTube refuses (error 153); it frames this page
instead, served over HTTPS, as `https://<host>/#<videoId>`.

- It receives only the video ID, in the URL fragment, and ignores anything that
  is not a YouTube video ID.
- It embeds `youtube-nocookie.com` and passes the player's state messages to
  the TV so the app knows when the trailer ends.
- It keeps subtitles off: `cc_load_policy=0`, then the player's `captions` and
  `cc` modules are unloaded once it is ready or playing.
- An optional `?t=<seconds>` query starts the video there, so the TV's Trailer
  button continues the trailer its page was playing.
- It sends no provider data, credentials or source addresses anywhere.

`index.html` is the canonical copy. Publish it unchanged (for example with
GitHub Pages) at the address in `publicTrailerRelay`
(`libs/tv/feature/src/trailer.tsx`). The inline script is allowed by the page's
own `Content-Security-Policy` hash: after editing the script, update the hash;
`libs/tv/testing/detail-trailer.test.ts` fails until it matches.
