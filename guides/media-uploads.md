# Media uploads

Places can carry a trailer video and an audio preview on the game page. Upload both from the place page on the Create site, in the Media section beside Cover and Gallery.

## Formats

Trailer accepts MP4, MOV, WebM, MKV and M4V video files. Audio preview accepts MP3, WAV, M4A, Ogg, Opus, FLAC, AAC, AIFF and WebM audio files.

The server checks the file extension and the container header, then reads the file to measure its length and tracks. Files that need it are converted on the server to WebM with VP9 video or Opus sound. A trailer also gets a still poster image taken from the video. Files uploaded already as WebM with VP9 or VP8 video or Opus sound are kept as sent. Only the converted copy is kept once conversion succeeds, so keep your original file.

## Limits

Each file can be at most 100 MB. Each file can be at most 10 minutes long, measured by the server from the file itself. A file longer than 10 minutes is refused at upload.

Media files use a separate storage pool from meshes and textures. The pool holds 500 MB per account and counts the copy that is stored after conversion, plus the trailer poster image. You can upload at most 5 media files per hour.

## Review

New media files wait for staff review before visitors can play them. While a file waits, only you can play it, from the place page on the Create site. Accounts that staff mark as trusted for media uploads publish straight away.

A file that still needs conversion shows as queued or converting on the place page and cannot be played by anyone, including you, until conversion finishes. Video conversion can take a few minutes. If conversion fails, the place page says the file could not be converted and offers a retry. Retrying uses the same uploaded file, so fix the problem or upload a different file if it fails again.

## Browser playback

Visitors play media in their browser. Some browsers cannot play WebM files, and older versions may fail even when a newer version plays the same file. When a browser cannot play a file, the game page says so instead of showing a broken player.

Older audio previews uploaded before server conversion existed may still be FLAC files, which do not play in every browser. If you hear nothing from an older preview, replace it with a current upload.

## See also

- [Publishing your place](publishing-your-place.md)
- [API Reference](../api/index.md)
