# photoGPSinfo

Version 1.1.1

A small bash script that prints the capture date, decimal GPS coordinates and
description (or title) of the photos currently selected in the macOS Photos
app.

It reads the info straight from the Photos library, so there is no need to
export the photos and run `exiftool` on them.
[osxphotos](https://github.com/RhetTbull/osxphotos)' `osxphotos inspect` gives
the same information but the coordinates are not in decimal degrees and so
must be converted before being used elsewhere. If osxphotos is installed, the
script uses it for one thing: Photos' AI-generated caption (see below).

## Usage

Select one or more photos in Photos, then:

```shell
photoGPSinfo
```

Output is one tab-separated line per photo, always four columns (filename,
date, coordinates, text):

```text
IMG_1234.HEIC	2026-09-14 08:42	38.8708,-106.2662	female dusky grouse
IMG_1235.HEIC	2026-09-14 09:15	38.8711,-106.2659	-
IMG_1236.HEIC	2026-09-14 11:02	-	-
```

- Latitude and longitude are signed decimal degrees (south and west are
  negative), ready to paste into Google Maps. They always use `.` as the
  decimal point, even on a Mac set to a region that writes decimals with a
  comma, so `lat,lon` stays unambiguous.
- The text column is the photo's Description if it has one, otherwise its
  Title, otherwise Photos' AI-generated caption marked `[AI]` (see below).
- A missing location or text shows `-`, so every line has the same columns
  for tools such as `cut` or `awk`. Tabs and line breaks inside the text
  become spaces, keeping one line per photo.
- The time is the capture time as Photos displays it.
- Coordinates are rounded to 4 decimal places by default (see below).

Options:

- `-d N` or `--decimals N` rounds coordinates to N decimal places (0–12,
  default 4).
- `--no-osxphotos` skips the AI caption lookup (see below).
- `--help` shows what the script does and its version.
- `--version` prints the version.

If nothing is selected, the script says so and exits with status 1. If
Photos can't be read, it prints Photos' error message and exits with status
1; when the cause is a missing Automation permission (error -1743), it also
says where to grant it.

## Empty values

The placeholder for a missing value is a single plain ASCII hyphen-minus,
`-` (U+002D). To find photos with no location, for example:

```shell
photoGPSinfo | awk -F '\t' '$3 == "-"'
```

A Description or Title that contains only whitespace or a lone dash (hyphen,
en dash, or em dash) is treated as empty. So is a Description of
"Looking for captions…", which Photos itself stores for a photo that has no
description.

`osxphotos inspect` shows its own placeholder for empty fields, such as
`Title: –`. When pasted from osxphotos output, that character came through as
an en dash, but it is osxphotos's display convention, not text stored in the
photo.

## Description, Title, and the AI-generated caption

The text column shows the first of these that has any text:

1. Description
2. Title
3. AI-generated caption, marked `[AI]`, for example
   `[AI] a close up of a bird sitting on a log near grass`

Photos' AI-generated caption isn't available through AppleScript. The Photos
AppleScript dictionary has no property for it; the only caption-related entry
is the Description field itself:

```shell
sdef /System/Applications/Photos.app | grep -i caption
```

shows just its `iptcCaption` key. So the script gets it from
[osxphotos](https://github.com/RhetTbull/osxphotos), which reads it from the
Photos library's analysis database:

- osxphotos runs only when at least one selected photo has no Description or
  Title, and then only once for all of them. Each run loads the whole
  library, which takes a few seconds.
- If osxphotos isn't installed, or isn't on the `PATH` the script runs with
  (Shortcuts and `cron` use a minimal `PATH`), the script prints no caption
  and no message, the same as `--no-osxphotos`.
- A photo that Photos hasn't captioned yet shows `-`.
- If osxphotos runs but doesn't behave as expected (it exits with an error,
  leaves out a photo, or returns no `ai_caption` text), the script prints
  everything osxphotos wrote to stderr, suggests `--no-osxphotos`, and exits
  with status 3 without printing any photo lines.
- osxphotos doesn't ask Photos which library is open. It reads the library
  Photos last recorded as its default, and reports it on the first line of
  its output (`Using last opened Photos library: …`). That should match the
  open library, but if a selected photo is missing from osxphotos's results,
  the error includes a hint that the libraries might differ. This hasn't
  been tested with more than one library.

The first run asks permission for Terminal to control Photos. If that was
denied, re-enable it in System Settings > Privacy & Security > Automation.

## Why round?

Photos reports coordinates to about 12 decimal places of a degree, which is
finer than a millionth of an inch on the ground. Most of those digits are
noise, for two reasons:

- A phone GPS is only accurate to about 15 feet under open sky, and often
  30–50 feet under trees or in canyons.
- The camera doesn't record decimal degrees. It records whole degrees plus
  minutes to 4 decimal places (for example, 39° 16.5407′), and the last place
  is worth about half a foot. Converting minutes to degrees means dividing by
  60, which produces repeating decimals like 39.275678333333. The trailing 3s
  carry no information.

At about 40° latitude, each decimal place is worth roughly:

| Decimal places | Rounding error (±) |
|---|---|
| 4 (default) | 18 ft |
| 5 | 2 ft |
| 6 | 2 in |

Four places, the default, roughly matches what the phone can actually deliver.
Use `-d 5` or `-d 6` if you need the extra digits for something else, but they
won't make the position more accurate.

## Why not a one-liner?

This looks like it should be enough:

```shell
osascript -e 'tell application "Photos" to get location of item 1 of (get selection)'
```

It works only when the photo was selected in the main Library view. When the
photo is selected inside an album, Photos hands back an album-scoped reference
and then fails to resolve it (error -1728). The script works around this Photos
bug by pulling the photo's ID out of the error message and looking the photo up
directly. The comments in the script explain the details.

## Deploy

Copy the script into `~/bin/`:

```shell
cp ~/photoGPSinfo/photoGPSinfo ~/bin/
```

That's the whole deploy step. `~/bin` needs to be on your `PATH`, and the script
needs to be executable (`chmod +x ~/photoGPSinfo/photoGPSinfo` once; `cp` keeps
the mode).

## License

MIT. See [LICENSE](LICENSE).
