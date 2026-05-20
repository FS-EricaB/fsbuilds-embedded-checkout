# FSBuilds Project Setup Guide
**How to set up a new FSBuilds project from scratch**

---

## Prerequisites (One-Time Setup)
These are already done on your machine. You only need to do these once ever.

- VS Code installed
- Node.js installed
- Git installed (via Xcode Command Line Tools)
- GitHub account created
- SSH key generated and added to GitHub
- Git identity configured

If you ever set up a new machine, the section at the bottom covers those one-time steps.

---

## Starting a New Project

### 1. Open VS Code
Open VS Code. Open a new terminal inside it: **Terminal → New Terminal** (or `` Ctrl+` ``).

---

### 2. Create Your Project Folder
In the terminal, run these one at a time:

```bash
cd ~
mkdir your-project-name
cd your-project-name
npm init -y
```

> **Naming convention:** Use `fsbuilds-` prefix for FSBuilds blog projects.
> Examples: `fsbuilds-embedded-checkout`, `fsbuilds-popup-checkout`, `fsbuilds-store-builder`

---

### 3. Open the Folder in VS Code

```bash
code .
```

> If `code .` throws an error: in VS Code hit **Cmd+Shift+P**, type `shell command`, and click **"Install 'code' command in PATH"**. Then try again.

Your project folder should now appear in the VS Code left sidebar with `package.json` inside it.

---

### 4. Update package.json
Click `package.json` in the sidebar and fill in:

```json
"description": "Your project description here",
"author": "Erica Barnett",
```

Save with **Cmd+S**.

---

### 5. Create Your HTML File

```bash
touch index.html
```

Click `index.html` in the sidebar to open it, paste in your starter code, and save with **Cmd+S**.

---

### 6. Run It Locally
To preview your page in a browser:

```bash
npx serve .
```

Say yes if it asks to install `serve`. It'll give you a `localhost:3000` URL — open that in your browser to see your page live locally.

To stop the server: hit **Ctrl+C** in the terminal.

---

### 7. Initialize Git and Make Your First Commit

```bash
git init
git add .
git commit -m "initial commit - your description here"
```

> `git add .` stages everything. `git commit` saves it with a message. You control both — nothing goes anywhere automatically.

---

### 8. Create a GitHub Repo
Go to **github.com** and create a new repository:
- Name it to match your local folder exactly
- Set it to **Public** (required for free GitHub Pages)
- **Do NOT** initialize with README, .gitignore, or license

---

### 9. Connect Local Folder to GitHub
Copy the SSH URL from your new repo (green **Code** button → SSH tab). It looks like:
`git@github.com:FS-EricaB/your-repo-name.git`

Then run:

```bash
git remote add origin git@github.com:FS-EricaB/your-repo-name.git
git push -u origin main
```

Your code is now on GitHub.

---

### 10. Enable GitHub Pages
In your GitHub repo:
1. Click **Settings**
2. Click **Pages** in the left sidebar
3. Under Source: **Deploy from a branch**
4. Under Branch: select **main**, folder `/ (root)`
5. Click **Save**

Your live URL will be: `https://fs-ericab.github.io/your-repo-name/`

It takes about a minute to go live.

---

## Day-to-Day: Pushing Updates

After making changes to your files:

```bash
git add .
git commit -m "describe what you changed"
git push
```

GitHub Pages will automatically update within a minute or two.

---

## Useful Terminal Commands

| Command | What it does |
|--------|-------------|
| `pwd` | Shows where you are |
| `ls` | Lists files in current folder |
| `cd folder-name` | Move into a folder |
| `cd ~` | Go back to home directory |
| `cd ..` | Go up one level |
| `mkdir name` | Create a new folder |
| `touch file.html` | Create a new file |
| `rm -rf folder-name` | Delete a folder (careful — no undo) |
| `npx serve .` | Start a local web server |
| `Ctrl+C` | Stop whatever is running in terminal |

---

## One-Time Setup (New Machine Only)

If you ever need to set up a new Mac from scratch:

**1. Install Xcode Command Line Tools**
```bash
xcode-select --install
```

**2. Install Node.js**
Download from nodejs.org

**3. Set Git identity**
```bash
git config --global user.name "Erica Barnett"
git config --global user.email "ebarnett@fastspring.com"
```

**4. Generate SSH key**
```bash
ssh-keygen -t ed25519 -C "ebarnett@fastspring.com"
```
Hit Enter through all prompts.

**5. Add SSH key to GitHub**
```bash
cat ~/.ssh/id_ed25519.pub
```
Copy the output. Go to **GitHub → Settings → SSH and GPG keys → New SSH key** and paste it in.

**6. Test the connection**
```bash
ssh -T git@github.com
```
Should say: `Hi FS-EricaB! You've successfully authenticated.`

---

*Guide built from first setup session, May 2026*
