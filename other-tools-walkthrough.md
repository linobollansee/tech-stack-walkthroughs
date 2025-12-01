# Other Tools Walkthrough

## Windows Terminal
### Basic Usage
**Opening:**
- Windows key → type "Terminal"
- Or Win+X → Windows Terminal

**Tab Management:**
- Ctrl+Shift+T: New tab
- Ctrl+Tab: Switch tabs
- Ctrl+Shift+W: Close tab
- Ctrl+Shift+D: Duplicate tab

**Panes:**
- Alt+Shift+Plus: Split pane horizontally
- Alt+Shift+Minus: Split pane vertically
- Alt+Arrow keys: Move between panes
- Ctrl+Shift+W: Close pane

### Settings Configuration (settings.json)
```json
{
  "defaultProfile": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
  "profiles": {
    "defaults": {
      "font": {
        "face": "Cascadia Code",
        "size": 11
      },
      "colorScheme": "One Half Dark",
      "opacity": 95,
      "useAcrylic": true
    },
    "list": [
      {
        "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
        "name": "PowerShell",
        "commandline": "powershell.exe",
        "startingDirectory": "%USERPROFILE%"
      },
      {
        "guid": "{2c4de342-38b7-51cf-b940-2309a097f518}",
        "name": "Ubuntu",
        "source": "Windows.Terminal.Wsl"
      },
      {
        "guid": "{574e775e-4f2a-5b96-ac1e-a2962a402336}",
        "name": "Git Bash",
        "commandline": "C:\\Program Files\\Git\\bin\\bash.exe",
        "icon": "C:\\Program Files\\Git\\mingw64\\share\\git\\git-for-windows.ico"
      }
    ]
  },
  "schemes": [
    {
      "name": "Custom Dark",
      "background": "#1e1e1e",
      "foreground": "#d4d4d4",
      "black": "#000000",
      "red": "#cd3131",
      "green": "#0dbc79",
      "yellow": "#e5e510",
      "blue": "#2472c8",
      "purple": "#bc3fbc",
      "cyan": "#11a8cd",
      "white": "#e5e5e5"
    }
  ],
  "actions": [
    {
      "command": "find",
      "keys": "ctrl+shift+f"
    },
    {
      "command": {
        "action": "splitPane",
        "split": "horizontal"
      },
      "keys": "alt+shift+minus"
    }
  ]
}
```

### Custom Keybindings
```json
{
  "actions": [
    { "command": "duplicateTab", "keys": "ctrl+shift+d" },
    { "command": "closeTab", "keys": "ctrl+w" },
    { "command": "newTab", "keys": "ctrl+t" },
    { "command": "prevTab", "keys": "ctrl+shift+tab" }
  ]
}
```

### Use Cases
- Modern terminal for Windows
- Multiple shells (PowerShell, CMD, WSL, Git Bash)
- Tabs, panes, customizable themes
- GPU-accelerated rendering

---

## Markdown
### Syntax Guide

**Headers:**
```markdown
# H1 Header
## H2 Header
### H3 Header
#### H4 Header
```

**Emphasis:**
```markdown
*italic* or _italic_
**bold** or __bold__
***bold italic***
~~strikethrough~~
```

**Lists:**
```markdown
Unordered:
- Item 1
- Item 2
  - Nested item
  - Another nested

Ordered:
1. First
2. Second
3. Third
```

**Links:**
```markdown
[Link text](https://example.com)
[Link with title](https://example.com "Title")
<https://example.com>
[Reference link][1]

[1]: https://example.com
```

**Images:**
```markdown
![Alt text](image.jpg)
![Alt text](https://example.com/image.jpg "Title")
```

**Code:**
````markdown
Inline `code` with backticks

```javascript
// Code block with syntax highlighting
function hello() {
    console.log("Hello!");
}
```
````

**Blockquotes:**
```markdown
> This is a quote
> Multiple lines
>
> > Nested quote
```

**Tables:**
```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |

Alignment:
| Left | Center | Right |
|:-----|:------:|------:|
| L    |   C    |     R |
```

**Horizontal Rule:**
```markdown
---
***
___
```

**Task Lists:**
```markdown
- [x] Completed task
- [ ] Incomplete task
- [ ] Another task
```

**Footnotes:**
```markdown
Here's a sentence with a footnote[^1].

[^1]: This is the footnote content.
```

### GitHub Flavored Markdown (GFM)
```markdown
@mentions, #issue-numbers, :emoji:

```diff
- removed line
+ added line
```

<details>
<summary>Collapsible section</summary>

Hidden content goes here

</details>
```

### Converting Markdown
```bash
# Using Pandoc
pandoc document.md -o document.pdf
pandoc document.md -o document.html
pandoc document.md -o document.docx

# Using marked (Node.js)
npm install -g marked
marked -i document.md -o output.html
```

### Use Cases
- Documentation, README files
- Blog posts, notes, wikis
- GitHub/GitLab/Bitbucket
- Static site generators (Jekyll, Hugo)

---

## FFmpeg
### Basic Commands

**Convert Video Format:**
```bash
ffmpeg -i input.mp4 output.avi
ffmpeg -i input.mov output.mp4
```

**Extract Audio:**
```bash
ffmpeg -i video.mp4 -vn -acodec copy audio.aac
ffmpeg -i video.mp4 audio.mp3
```

**Compress Video:**
```bash
# Reduce file size
ffmpeg -i input.mp4 -vcodec libx264 -crf 28 output.mp4

# CRF: 0 (lossless) to 51 (worst), 23 is default
```

**Resize Video:**
```bash
# Scale to 720p
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4

# Scale to width, keep aspect ratio
ffmpeg -i input.mp4 -vf scale=640:-1 output.mp4
```

**Trim Video:**
```bash
# From 00:30 to 01:30
ffmpeg -i input.mp4 -ss 00:00:30 -to 00:01:30 -c copy output.mp4

# First 10 seconds
ffmpeg -i input.mp4 -t 10 -c copy output.mp4
```

**Concatenate Videos:**
```bash
# Create file list
echo "file 'video1.mp4'" > files.txt
echo "file 'video2.mp4'" >> files.txt

# Concatenate
ffmpeg -f concat -safe 0 -i files.txt -c copy output.mp4
```

**Extract Frames:**
```bash
# Every frame as image
ffmpeg -i video.mp4 frame%04d.png

# One frame per second
ffmpeg -i video.mp4 -vf fps=1 frame%04d.png

# Single frame at 5 seconds
ffmpeg -ss 00:00:05 -i video.mp4 -frames:v 1 thumbnail.jpg
```

**Create Video from Images:**
```bash
# From image sequence
ffmpeg -framerate 30 -i frame%04d.png -c:v libx264 output.mp4

# From single image (5 seconds)
ffmpeg -loop 1 -i image.jpg -t 5 -c:v libx264 output.mp4
```

**Add Audio to Video:**
```bash
ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac output.mp4
```

**Remove Audio:**
```bash
ffmpeg -i input.mp4 -c:v copy -an output.mp4
```

**Create GIF:**
```bash
# From video
ffmpeg -i input.mp4 -vf "fps=10,scale=320:-1:flags=lanczos" output.gif

# High quality
ffmpeg -i input.mp4 -vf "fps=15,scale=640:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" output.gif
```

**Record Screen:**
```bash
# Windows (with GDI)
ffmpeg -f gdigrab -framerate 30 -i desktop output.mp4

# Linux (X11)
ffmpeg -f x11grab -framerate 30 -s 1920x1080 -i :0.0 output.mp4

# macOS
ffmpeg -f avfoundation -i "1" output.mp4
```

**Stream to YouTube/Twitch:**
```bash
ffmpeg -re -i input.mp4 -c:v libx264 -preset veryfast -maxrate 3000k \
  -bufsize 6000k -pix_fmt yuv420p -g 50 -c:a aac -b:a 160k -ac 2 \
  -ar 44100 -f flv rtmp://a.rtmp.youtube.com/live2/STREAM_KEY
```

### Batch Processing
```bash
# PowerShell: Convert all MP4 to AVI
Get-ChildItem *.mp4 | ForEach-Object {
    ffmpeg -i $_.Name ($_.BaseName + ".avi")
}

# Bash: Convert all videos
for i in *.mp4; do
    ffmpeg -i "$i" "${i%.mp4}.avi"
done
```

### Get Video Info
```bash
ffmpeg -i video.mp4
# Or use ffprobe for detailed info
ffprobe -v quiet -print_format json -show_format -show_streams video.mp4
```

### Use Cases
- Video/audio conversion, compression
- Editing, trimming, merging
- Streaming, screen recording
- Format support for virtually all codecs

---

## TOR (The Onion Router)
### Installation & Basic Use

**Windows:**
1. Download Tor Browser from torproject.org
2. Install and run
3. Connect to Tor network
4. Browse anonymously

**Verify Connection:**
- Visit check.torproject.org
- Should show "Congratulations. This browser is configured to use Tor."

### Tor Browser Features
**Security Levels:**
- Standard: All features enabled
- Safer: Disables some JavaScript features
- Safest: JavaScript disabled on non-HTTPS sites

**New Identity:**
- Click onion icon → New Identity
- Gets new Tor circuit and clears cookies

**New Circuit:**
- Onion icon → New Circuit for this Site
- Changes exit node for current site

### Command Line Tor
```bash
# Install (Debian/Ubuntu)
sudo apt install tor

# Start Tor service
sudo systemctl start tor

# Check status
sudo systemctl status tor

# Configure proxy (usually 127.0.0.1:9050)
```

### Using Tor with Applications

**cURL:**
```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
```

**Python (requests):**
```python
import requests

proxies = {
    'http': 'socks5h://127.0.0.1:9050',
    'https': 'socks5h://127.0.0.1:9050'
}

response = requests.get('https://check.torproject.org/api/ip', proxies=proxies)
print(response.json())
```

**Firefox (Manual Configuration):**
1. Settings → Network Settings → Manual proxy
2. SOCKS Host: 127.0.0.1, Port: 9050
3. Select SOCKS v5
4. Check "Proxy DNS when using SOCKS v5"

### torrc Configuration
```
# /etc/tor/torrc (Linux) or Browser/TorBrowser/Data/Tor/torrc (Windows)

# SOCKS port
SOCKSPort 9050

# Control port
ControlPort 9051
HashedControlPassword your_hashed_password

# Exit nodes (specific countries)
ExitNodes {us},{ca},{uk}
StrictNodes 1

# Entry nodes
EntryNodes {de},{fr}

# Hidden service
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:8080
```

### Creating Hidden Service (.onion site)
```bash
# Edit torrc
sudo nano /etc/tor/torrc

# Add:
HiddenServiceDir /var/lib/tor/my_service/
HiddenServicePort 80 127.0.0.1:8080

# Restart Tor
sudo systemctl restart tor

# Get .onion address
sudo cat /var/lib/tor/my_service/hostname
```

**Run local web server:**
```bash
# Python simple server
python -m http.server 8080

# Now accessible via .onion address
```

### Use Cases
- Anonymous browsing, privacy protection
- Bypass censorship, access blocked sites
- Hidden services (.onion sites)
- Secure communications
- Research, journalism, activism

### Best Practices
- Always use HTTPS when possible
- Don't maximize Tor Browser window (fingerprinting)
- Don't install browser extensions
- Don't torrent over Tor
- Don't open documents while online
- Use bridges if Tor is blocked in your country
