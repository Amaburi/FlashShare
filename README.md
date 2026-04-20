# ⚡ FlashShare

FlashShare is a high-speed, zero-setup CLI tool for transferring files between computers on the same local network (Wi-Fi/LAN) using raw TCP streams. No cloud, no heavy apps, just magic codes.

## 🚀 Installation

### 1. Installation on macOS/Linux
Move the binary to your local bin directory to use it from anywhere:

```bash
# Move the binary
sudo mv flashshare /usr/local/bin/

# Make it executable (if not already)
sudo chmod +x /usr/local/bin/flashshare
```

### 2. Installation on Windows
1. Create a folder (e.g., `C:\tools`).
2. Move `flashshare.exe` (or `flashshare`) into that folder.
3. Add the folder to your System environment variables:
   - Search for **"Edit the system environment variables"** in Start.
   - Click **Environment Variables**.
   - Under **System variables**, find **Path** and click **Edit**.
   - Click **New** and paste the path to your folder (e.g., `C:\tools`).
   - Click **OK** on all windows.
4. Restart your terminal (Command Prompt or PowerShell).

### 3. Adding to System PATH (Alternative for macOS/Linux)
If you want to keep the binary in a custom folder, add that folder to your shell profile (~/.zshrc or ~/.bash_profile):

```bash
export PATH="$PATH:/path/to/your/folder"
```

## 📖 Usage

### Sending a File
1. On the sender PC, run:
   ```bash
   flashshare send <your-file>
   ```
2. Note the **Magic Code** (e.g., `57-alpha`).

### Receiving a File
1. On the receiver PC, run:
   ```bash
   flashshare receive <magic-code>
   ```
2. Confirm the overwrite if the file already exists.

## 🔍 How the "Magic Code" Works
To avoid typing long IP addresses, FlashShare uses **Subnet Matching**:
- The "57" in `57-alpha` is the last part of the sender's IP.
- The receiver automatically figures out the rest of the IP by looking at its own network address.
- *Note: Both computers must be on the same local network.*

## 🛠️ Features
- **Raw TCP Streaming**: Maximum speed allowed by your hardware/network.
- **Zero Configuration**: No need to know IP addresses or manage ports.
- **Conflict Protection**: Notifies the receiver if a file with the same name exists.
- **Progress Tracking**: Real-time progress bar with transfer speed.
