## Online Classroom (Simple)

A **simple online classroom** built with **HTML, CSS, and JavaScript**.

### Features

- **Tabs/Menus**: Dashboard, Classrooms, Call, Settings
- **Create classrooms** with a shareable **classroom code**
- **Join classrooms** using the code (stored on your device/browser)
- **Participants list**: add/remove students by **email (Gmail supported)** and name
- **Announcements**: post and delete (local only)
- **Call (Meet-like)**: start/join a video call using a **shareable room link**

### How to run (Windows)

Option A (recommended): use a local server.

1. Open PowerShell in this project folder.
2. Run:

```bash
python -m http.server 5500
```

3. Open in your browser:

`http://localhost:5500`

Option B: open `index.html` directly (some browsers may block call embed in file:// mode).

### How calls work

This project uses a **public Jitsi meeting room** so calls work instantly without any backend.

- Everyone must use the **same room name** (that’s the group call).
- If the embedded preview is blocked, click **“Open in new tab”** in the Call tab.


