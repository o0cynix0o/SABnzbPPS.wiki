# Getting Started (Windows Only)

This project is **Windows-only**. You must provide the required binaries in the `App` folder (`HandBrakeCLI.exe` and `ffprobe.exe`).

## Required Downloads
- **HandBrakeCLI.exe**: Download HandBrake for Windows (the installer includes `HandBrakeCLI.exe`), then copy it into `App/`.  
  [HandBrake for Windows downloads](https://handbrake.fr/downloads.php)
- **ffprobe.exe**: Download FFmpeg (Windows build), then copy `ffprobe.exe` into `App/`.  
  [FFmpeg downloads](https://ffmpeg.org/download.html)

You don't need to install HandBrake for Windows, but you may choose to install it if you want to adjust or view preset settings using the HandBrake GUI. You can download it from the [HandBrake for Windows page](https://handbrake.fr/downloads.php).

## Folder Structure (Expected)
```
SABnzbPPS/
  App/
    HandBrakeCLI.exe
    ffprobe.exe
  Presets/
    SuperShrinkHD.json
    SuperShrink4K.json
  TXT/
    FilesToBeProcessed.txt
    FilesToBeProcessed_v2.txt
    MoviesToBeProcessed.txt
    ShowsToBeProcessed.txt
  Log/
  ReEncodedFiles/
  Movies.bat
  Movies.py
  TVShows.bat
  TVShows.py
  Torrent.bat
  Torrents.py
  Shrink.bat
  Shrink.py
```

## How It Works
1. Download client triggers a `.bat` file on completion.
2. The `.bat` file writes the file list into a TXT file in `TXT/`.
3. The corresponding Python script reads that TXT file, probes the media, reencodes with HandBrake, and then triggers Sonarr or Radarr (if applicable).
4. The reencoded files are written directly into `ReEncodedFiles/` (no subfolders).

## Script Mapping
- **SABnzbd (NZBs)**
  - `Movies.bat` + `Movies.py`: Radarr imports
  - `TVShows.bat` + `TVShows.py`: Sonarr imports
- **qBittorrent (torrents)**
  - `Torrent.bat` + `Torrents.py`: Handles both Movies and Shows based on category
- **Manual**
  - `Shrink.bat` + `Shrink.py`: Manual reencodes only (no API calls)

## SABnzbd Setup (Movies/TV)
SABnzbd already uses category to choose which post-processing script to run. That means:
- `Movies.bat` and `TVShows.bat` **only read the first argument** (the final directory or file path)
- They **do not** use category internally

Recommended SAB post-processing scripts:
- Category `Movies` → `Movies.bat`
- Category `Shows` (or `TVShows`) → `TVShows.bat`

Notes:
- SAB passes extra arguments (job name, status, etc.) — the batch scripts ignore those by design.
- The scripts recursively scan the final directory, so a full season folder works.

## qBittorrent Setup (Torrents)
Set qBittorrent → Options → Downloads → “Run external program on torrent completion” to:
```
"D:\Path\To\SABnzbPPS\Torrent.bat" "%F" "%L"
```
Where:
- `%F` = content path (root folder for multifile torrents)
- `%L` = category/label

**Important:** `Torrents.py` currently expects categories **exactly**:
- `Movies`
- `Shows`

If you use different category names in qBittorrent, update `API_MAPPING` in `Torrents.py`.

## Manual Reencoding
Drag and drop a file or folder onto `Shrink.bat`.
- It writes paths into `TXT/FilesToBeProcessed_v2.txt`
- `Shrink.py` reencodes everything it finds

## Output
All reencoded files are written directly to:
```
ReEncodedFiles\
```
Files are named `*_converted.mkv`.

## Logs
Runtime logs are written to:
```
Log\encode_log_YYYYMMDD_HHMMSS.txt
```

## Common Troubleshooting
- **Nothing happens:** verify `HandBrakeCLI.exe` and `ffprobe.exe` are in `App/`.
- **Wrong API called:** check the torrent category matches `Movies` or `Shows`.
- **Files skipped:** check that file extensions are supported and that the paths exist.

## Supported Extensions
```
.mp4 .mkv .mpg .mpeg .avi .webm .divx .m2ts .iso .m4v .ts
```

## Optional: Update Category Names
If you want to use different qBittorrent categories, edit:
```
SABnzbPPS/Torrents.py
```
and update `API_MAPPING` keys to match your category strings.