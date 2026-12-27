# Changelog

## 0.2.4 - 2026-12-27

- Release 0.2.4.
- Recordings with G.711 or G.726 sound are saved and played as MKV, also when MP4 is
  chosen. The camera can't put that sound into an MP4 and answered with an empty file,
  so the export failed after three tries.
- The page asks the camera which formats it can export. Before, it offered MP4 from
  AXIS OS 12 on, but AXIS OS 12.3 can export MKV only, so exports failed with HTTP 400.
- On AXIS OS 11.11, which exports MKV only: when another disk was chosen while the
  page was still loading, it could ask for MP4, and the export failed with HTTP 400.
  The list now waits until the page knows what the camera can export.

## 0.2.3 - 2026-12-22

- Release 0.2.3.
- New look for the app's page, like Event Engine and the camera's own pages: light
  and dark, and a layout for phones. All settings and functions are the same.
- The page tells when there is a newer version, with a link to it, and has a
  *Check for updates* button. The browser asks GitHub at most once a day.
- After an update, the browser fetches the page's new style and script files by itself.
  Before, it could go on using the old ones, and the page looked wrong until a forced refresh.

## 0.2.2 - 2026-12-20

- Release 0.2.2.
- On AXIS OS 11.11, offer MKV only and play recordings as MKV: the camera
  answers an MP4 export with HTTP 400 there.

## 0.2.1

- Avoid incomplete regular-expression escaping when reading camera parameters
  by matching parameter names exactly.

## 0.2.0

- Filters for time of day, minimum and maximum length, and event.
- Expected size per recording and for the selection, from a short sample of
  each codec and resolution.
- File name pattern with camera name, model, serial number, date, time, codec,
  event and more, plus a custom name per recording.
- Optional metadata file (`.json`) next to each recording, and a CSV report of
  every export.
- Per-recording export status, two automatic retries, and a *Retry failed*
  button. Failed or cancelled exports no longer leave an empty file in the
  folder.

## 0.1.0

- Initial release: list Edge Storage recordings, filter by date, type, codec
  and text, select many, and export them as MP4 or MKV into a chosen folder or
  as browser downloads.
- Built-in player to review recordings (H.264, H.265, AV1) with seeking and
  clip start/end marks that limit what gets exported.
