# Rodolfo Castillo - Portfolio Website

Professional portfolio site deployable to GitHub Pages at **rodolfocastillo-jpg.github.io**

## File Structure

```
/
├── index.html           # Main page
├── styles.css           # All styles
├── script.js            # Animations & interactivity
├── Rodolfo_Castillo.pdf # Downloadable resume
├── assets/
│   └── headshot.jpg     # Profile photo
└── README.md
```

## Deploy to GitHub Pages (Step-by-Step)

### 1. Create the Repository

1. Go to [github.com/new](https://github.com/new)
2. Repository name: **rodolfocastillo-jpg.github.io** (must match your username exactly)
3. Set to **Public**
4. Do NOT initialize with README (you already have files)
5. Click **Create repository**

### 2. Push Your Files

Open Terminal, navigate to this folder, and run:

```bash
cd ~/Desktop/"Rodolfo Castillo"

git init
git add index.html styles.css script.js README.md Rodolfo_Castillo.pdf assets/headshot.jpg
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/rodolfocastillo-jpg/rodolfocastillo-jpg.github.io.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** > **Pages** (in the left sidebar)
3. Under "Source", select **Deploy from a branch**
4. Branch: **main**, folder: **/ (root)**
5. Click **Save**

### 4. Visit Your Site

After 1-2 minutes, your site will be live at:

**https://rodolfocastillo-jpg.github.io**

## Updating the Site

To make changes later:

```bash
cd ~/Desktop/"Rodolfo Castillo"
git add -A
git commit -m "Update portfolio"
git push
```

Changes go live within a few minutes.
