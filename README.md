
<h1 align="center">🖼️ Wallpaper Engine Workshop Downloader</h1>
 
<p align="center">
  <img src="resources/icon.ico" alt="Wallpaper Engine Tool Logo" width="128">
</p>

<p align="center">
  <b>Browse, search, and download Steam Workshop wallpapers directly into Wallpaper Engine — no official Steam copy required!</b>
</p>

<p align="center">
  • <a href="#features">Features</a> •
  <a href="#preview">Preview</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#changelog">Changelog</a> •
</p>

---

<h2 align="center">📺 Preview</h2>

<p align="center">

 https://github.com/user-attachments/assets/cf1a053c-b9c0-4059-a000-ccd37d8d4d07

</p>

<p align="center">
 <img width="1920" height="1057" alt="image" src="https://github.com/user-attachments/assets/eedcec28-3482-4c72-9077-38feb79b320c" />
 <img width="1920" height="1057" alt="image" src="https://github.com/user-attachments/assets/f78af360-0ad8-4853-9508-24c891cbb8bd" />
</p>

---

<h2 align="center">✨ Features</h2>

| Feature | Description |
|---------|-------------|
| 🔍 **Browse Workshop** | Explore trending, most popular, most recent, and most subscribed wallpapers |
| 🔎 **Search** | Search by keywords or paste a Workshop ID directly |
| 📅 **Time Filters** | Filter by today, week, month, 3 months, 6 months, year, or all time |
| 📥 **One-Click Download** | Download wallpapers directly to your Wallpaper Engine folder |
| 📊 **Real Progress** | Live download progress — no more fake bars or freezing at 97% |
| 📁 **Auto-Detection** | Automatically detects your Wallpaper Engine installation via registry |
| 🗂️ **Manage Downloads** | View, open folders, and remove downloaded wallpapers |
| ⭐ **Ratings Display** | See Steam Workshop ratings at a glance |
| 🖥️ **Modern UI** | Beautiful dark-themed interface with responsive design |
| 📄 **Pagination** | Navigate through workshop pages easily |

---

<h2 align="center">📋 Requirements</h2>

- [**Microsoft .NET 9.0**](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-9.0.308-windows-x64-installer)
- **Windows OS** (uses Windows Registry for path detection)
- **Wallpaper Engine** installed via Steam
- **Python 3.8+** (only if running from source)

---

<h2 align="center">🚀 Installation</h2>

### Option 1: Download Pre-built Executable (Recommended)

1. Go to the [Releases](https://github.com/TheGrapeJuice/Wallpaper-Engine-Tool/releases) page
2. Download the latest `wallpaper.engine.tool.zip`
3. Extract the zip — keep **`Wallpaper Engine Tool.exe`** and the **`DepotDownloaderMod`** folder together in the same directory
4. Run `Wallpaper Engine Tool.exe`

> **Note:** The `DepotDownloaderMod` folder must remain next to the exe. Do not move the exe out of the extracted folder on its own.

### Option 2: Run from Source

```bash
# Clone the repository
git clone https://github.com/TheGrapeJuice/Wallpaper-Engine-Tool.git
cd Wallpaper-Engine-Tool

# Install dependencies
pip install -r requirements.txt

# Run the application
python wallpaper_engine_tool.py
```

---

<h2 align="center">📖 Usage</h2>

### Browsing Wallpapers

1. Launch the application
2. The **Top** tab shows trending workshop wallpapers
3. Use the dropdown menus to change:
   - **Sort Method**: Most Popular, Most Recent, Last Updated, Most Subscribed
   - **Time Period**: All Time, Today, Week, Month, etc.
4. Use **Prev/Next** buttons to navigate pages

### Searching

- **By Keywords**: Type in the search box and press Enter
- **By Workshop ID**: Paste a Workshop ID (e.g., `3309647577`) directly into the search box and press Enter

### Downloading

1. Find a wallpaper you like
2. Click the **Download** button
3. Watch real-time progress — large wallpapers may take a few minutes
4. The wallpaper is automatically saved to your Wallpaper Engine folder when complete

### Managing Downloads

1. Switch to the **Downloaded** tab
2. View all your downloaded wallpapers
3. Click **Open folder** to view files in Explorer
4. Click **Remove** to delete a wallpaper

---

<h2 align="center">⚠️ Disclaimer</h2>

This tool is for personal use only. Please respect Steam's Terms of Service and the rights of wallpaper creators. Downloaded wallpapers are saved to your local Wallpaper Engine folder and are intended for personal enjoyment.

---

<h2 align="center" id="changelog">📝 Changelog</h2>

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

### v2.0.0 — Latest
- Fixed the 97% freeze — downloads now show real progress and complete cleanly
- Downloads run in the background; UI stays fully responsive during transfers
- Fixed Workshop ID search when typed directly into the search box
- Raised download timeout to 10 minutes for large wallpapers
- Various reliability and security fixes

### v1.0.0
- Initial release
