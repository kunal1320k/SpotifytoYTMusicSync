# SpotifytoYTMusicSync

A local CLI tool to sync Spotify playlists to YouTube Music without requiring Spotify Developer API credentials.

## Overview

- **No Spotify API keys required**: Fetches public Spotify playlist data directly without a developer account.
- **Fuzzy track matching**: Uses `rapidfuzz` to match Spotify tracks against YouTube Music search results.
- **Duplicate & cache handling**: Skips tracks already present in the target playlist and tracks local sync state in `sync_cache.json`.
- **Dry-run support**: Preview planned changes before modifying any YouTube Music playlists.

## Prerequisites

- Python 3.10+
- A YouTube Music account

## Installation

```bash
git clone https://github.com/kunal1320k/SpotifytoYTMusicSync.git
cd SpotifytoYTMusicSync
python -m venv .venv
```

Activate the virtual environment:
- **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
- **Windows (CMD):** `.venv\Scripts\activate.bat`
- **macOS / Linux:** `source .venv/bin/activate`

Install dependencies and create your local config:

```bash
pip install -r requirements.txt
```

Copy the example configuration:
- **Windows:** `copy config.example.py config.py`
- **macOS / Linux:** `cp config.example.py config.py`

## Usage

Run the interactive CLI:

```bash
python app.py
```

### 1. Authenticate YouTube Music
Run `python setup_browser_auth.py` (or select the auth option in `app.py`) and paste your browser request headers:
- **Firefox:** Copy **Request Headers** from a YouTube Music request in DevTools.
- **Chrome / Brave:** Copy as **cURL (bash)**.

This saves your session locally to `browser_auth.json`.

### 2. Configure Playlists
Edit `config.py` with your Spotify playlist IDs (the ID after `/playlist/` in the URL):

```python
SPOTIFY_PLAYLIST_IDS = [
    "37i9dQZF1DXcBWIGoYBM5M",
]

# Optional: map specific Spotify playlists to specific YouTube Music playlists
PLAYLIST_MAPPING = {
    # "SPOTIFY_PLAYLIST_ID": "YTMUSIC_PLAYLIST_ID",
}
```

### 3. Sync
Use `app.py` to run a sync or dry-run, or run `sync_playlists.py` directly.

## Project Structure

- `app.py` — Interactive CLI menu.
- `sync_playlists.py` — Playlist fetching, matching, and syncing logic.
- `setup_browser_auth.py` — YouTube Music browser header authentication helper.
- `create_ytmusic_playlist.py` — Helper to create target YouTube Music playlists.
- `config_updater.py` — Configuration management utilities.
- `config.example.py` — Template for `config.py`.
- `utils/` — Client wrappers, authentication, validation, and CLI UI helpers.

## Notes

- `config.py`, `browser_auth.json`, `sync_cache.json`, and `sync_log.txt` are git-ignored so local credentials, settings, and runtime state stay on your machine.
- If you previously used an older API-based release, see the repository Releases page; the `main` branch uses the no-API approach.
