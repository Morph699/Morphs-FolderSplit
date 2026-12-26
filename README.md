<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/d4541707-609b-455f-b9ac-f738c0034d93" />

### **Morphs FolderSplit — Massive Folder Batch Organizer**

**Stop Android galleries and file pickers from freezing on giant folders.**

When a single folder (like `Download`, `DCIM/Camera`, `Pictures`, or `WhatsApp Images`) grows past 10,000–50,000+ files, Android’s gallery, file pickers, and browser apps slow to a crawl or crash trying to generate thumbnails all at once.

**Morphs FolderSplit** generates fast, safe, copy-paste **Termux** commands (and downloadable `.sh` scripts) that split massive directories into clean, manageable subfolders in minutes—using zero extra storage and zero browser memory.

#### **Key Features**
* **Smart Adaptive Batch Sizing (Auto Mode):** Automatically splits folders up to **40,000 files** at **5% per folder** (with a customizable minimum floor), and automatically caps anything **over 40,000 files** at **2,000 files per folder**. Also includes Fixed presets (`500`, `1,000`, `2,000`, custom) and Custom `%` mode with a live preview table.
* **High-Speed Python 3 Engine + Pinned Green Progress Bar:** Uses Python’s native filesystem moves (`os.scandir` + `os.rename`) to avoid slow per-file shell overhead. Displays a **Termux `apt`-style green progress bar pinned to the bottom of the screen**—dynamically sized to your phone width so it never wraps—with scrolling batch status lines and clean **Ctrl+C** pause/terminal restore. Includes a zero-dependency Bash fallback.
* **Gap-Aware Smart Resume & Collision Safety:** Pick up right where you left off. Automatically scans from `batch_1` upward to match existing batch sizing, fill any missing/empty/partial batch gaps first before creating higher-numbered folders, and never overwrite existing files.
* **`.nomedia` Gallery Shield:** Automatically drop `.nomedia` files into created batch folders (and optionally the parent folder) to stop Android galleries from hashing and indexing thousands of files until you’re ready.
* **Guided First-Time Termux Setup:** Built-in quick link to the official **GitHub** Termux releases (with a note that F-Droid works too and to avoid the outdated Play Store build), plus one-tap copy cards for `termux-setup-storage` and optional `pkg install python -y`.
* **Smart Path Builder & Ready-to-Run Paste:** One-tap presets for `Download`, `DCIM/Camera`, `Pictures`, and `WhatsApp`, automatic space quoting, and a trailing newline on every copied command so pasting into Termux runs cleanly.
* **Dry-Run Plan, Undo / Flatten & Filters:** Preview exact file counts and batch slots before moving anything, undo splits back to the parent folder (with optional `.nomedia` cleanup), filter by Images, Videos, Media, Documents, or custom extensions, choose sort order, and optionally run `termux-media-scan` to refresh your gallery.
* **Lightweight & Fully Customizable:** 100% Free (donation-supported), offline-first, with 11 unlocked themes (defaulting to Nordic Frost) plus a **side-by-side Live-Drag Theme Mixer** with automatic WCAG contrast protection, adjustable font sizing, Notch Safe-Zone buffer, fullscreen mode, protected developer support relay, and pure-RAM reset.

#### **Ideal Companion For**
Organizing massive photo and download archives before loading batches into **Morphs PhotoSort**, **DupeSweep**, **EXIF-Zero**, or **FileRenamer**.
