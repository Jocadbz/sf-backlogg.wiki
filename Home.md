Welcome! This guide is designed for everyone, including those who have never written a line of code. By the end of this, you will have your own personal website to track and review video games.

---

## 1. Getting Started

### Prerequisites
Before we begin, you need one piece of software: **Hugo**.
*   **Windows:** [Download the latest `hugo_extended_..._windows-amd64.zip`](https://github.com/gohugoio/hugo/releases), extract `hugo.exe`, and put it somewhere accessible.
*   **Mac/Linux:** Use Homebrew (`brew install hugo`) or your package manager.

### Running the Site
1.  Download this project folder.
2.  Open your computer's terminal (Command Prompt or Terminal).
3.  Navigate to the folder: `cd path/to/folder`.
4.  Type `hugo serve` and hit Enter.
5.  Open your web browser and go to `http://localhost:1313`.

You should see the site live! As you make changes to files, the site will update automatically.

---

## 2. Customizing the Look (`hugo.yaml`)

The file `hugo.yaml` is the "Control Center" of your site. Open it in any text editor (Notepad, TextEdit, or VS Code).

### Basic Info
Find the `params:` section. You can change your name, bio, and avatar here.
```yaml
params:
  site_name: "My Game Corner"
  author: "Joca"
  bio: "I love RPGs and indie games."
  avatar: "https://your-image-url.com/me.jpg"
```

### Adding Social Links
To add social media links to your profile sidebar, edit the `hugo.yaml` file:
1.  Open `hugo.yaml`.
2.  Find the `socials` section under `params`.
3.  Add your links in this format:
    ```yaml
    socials:
      - name: "Twitter"
        url: "https://twitter.com/yourhandle"
        icon: "🐦" 
      - name: "GitHub"
        url: "https://github.com/yourusername"
        icon: "🐙"
    ```
    *   **name**: The name of the platform (appears on hover).
    *   **url**: The link to your profile.
    *   **icon**: An emoji or text to represent the link.

### Changing Colors
We built a simple theme engine. Under `params: colors:`, you can change the hexadecimal color codes to match your colors.

*   **background:** The main background color of the page.
*   **foreground:** The background color for cards and boxes.
*   **header:** The color of the top navigation bar.
*   **text:** The main text color (ensure it contrasts well with the background!).
*   **accent:** Used for stars, active tabs, and highlights.

> **Tip:** Google "Color Picker" to find hex codes (codes look like `#ff0000`).

---

## 3. Adding Games

This site uses a **"Folder per Game"** structure. This keeps your images and text organized.

### Step 1: Create the Folder
Go to the `content/games/` folder. Create a new folder for your game, e.g., `content/games/elden-ring`.

### Step 2: Add the Cover Art
You have two options to add the game's poster:

**Option A: Local File (Recommended)**
Save the image as `cover.jpg` (or `.png`) inside your new `content/games/elden-ring/` folder.

**Option B: Image Link**
If you don't want to download the image, you can paste a URL into the `index.md` file (see below).

### Step 3: Create the Info File
Inside that same folder, create a file named `index.md`. Paste this template into it:

```markdown
---
title: "Elden Ring"
date: 2026-02-11
draft: false
cover_image: ""  # Optional: Paste an image URL here if you didn't use a local cover.jpg
rating: 5
platform: "PC"
completion_status: "Completed"
---

Write your review here! You can use **bold** text, *italics*, or lists.
This is where your thoughts go.
```

### Valid Options
*   **rating:** A number from 0 to 5 (e.g., `3.5`, `5`).
*   **completion_status:** Use one of these exact words to get the correct colored dot:
    *   `Playing` (Blue)
    *   `Backlog` (Pink)
    *   `Wishlist` (Yellow)
    *   `Completed` (Green)
    *   `Shelved` (Grey)

---

## 4. Setting Your Favorites

Your profile has a special "Favorites Rack" at the top. It holds exactly 5 games.

1.  Open `hugo.yaml`.
2.  Find the `favorites:` list.
3.  Add the **folder names** of your games (not the titles).

**Example:**
If you have `content/games/elden-ring` and `content/games/super-mario`, do this:

```yaml
favorites:
  - "elden-ring"
  - "super-mario"
  # Add up to 5 games
```

### The "King" Layout
This theme uses a unique podium layout for your top 5 games. The order you list them in `hugo.yaml` matters!

*   **1st Item:** Goes in the **MIDDLE** (The King/Crown spot).
*   **2nd Item:** Goes to the far left.
*   **3rd Item:** Goes to the middle left.
*   **4th Item:** Goes to the middle right.
*   **5th Item:** Goes to the far right.

**Visual Order:** `[ 2nd ] [ 3rd ] [ 1st 👑 ] [ 4th ] [ 5th ]`

---

## 5. Importing from Backloggd
If you have a Backloggd account, you can automatically import your games, ratings, and reviews using our scraper script.

### Prerequisites: Python Setup
To run the scraper, you must have Python installed.

**Windows:**
1.  Download Python from [python.org](https://www.python.org/downloads/).
2.  Run the installer and **check "Add Python to PATH"**.
3.  Open Command Prompt and run: `pip install cloudscraper beautifulsoup4 requests`

**Mac:**
1.  Open Terminal.
2.  Install via Homebrew: `brew install python3` (or download from python.org).
3.  Run: `pip3 install cloudscraper beautifulsoup4 requests`

**Linux:**
1.  Open Terminal.
2.  Install Python/Pip (e.g., `sudo apt install python3 python3-pip`).
3.  Run: `pip3 install cloudscraper beautifulsoup4 requests`

### Method A: Automatic (Recommended)
1.  **Open your terminal** in this project folder.
2.  **Install dependencies:**
    *   `pip install cloudscraper beautifulsoup4 requests`
3.  **Run the command:**
    *   `python3 scrape_backloggd.py [your_username]`
    *   (Example: `python3 scrape_backloggd.py jocaboy`)
4.  **Wait** for the script to finish.
### Method B: Manual Cookie (If you get 403 Errors)
If Method A fails with "403 Forbidden", Backloggd is blocking the bot.
1.  Export your cookies from your browser (using an extension like "Get cookies.txt LOCALLY").
2.  Save the file as `cookies.txt` in this project folder.
3.  Run the script:
    *   `python3 scrape_backloggd.py [your_username] --cookie cookies.txt`
**Note:** The script will automatically pull image URLs for the covers, so you don't need to download them manually!
## Reliability Warning
**Important:** The scraper is an automated tool and may not be 100% accurate. Common issues include:
*   **Dates:** The date extracted might default to today's date if the review date isn't found or parsed correctly.
*   **Text:** Review text might have formatting issues or missing newlines.
*   **Platform:** The script attempts to find the platform in the review card, but it may default to "PC" or be incorrect if the layout changes.
---

## 6. Deployment Guides

You can host this website for free! Here are instructions for the most popular platforms.

### Option A: GitHub Pages (Recommended)
This is the best option because it offers **automatic deployment**. You just upload your files to GitHub, and every time you add a game, the site updates itself.

1.  Create a new repository on GitHub named `yourusername.github.io`.
2.  Upload this entire project folder to that repository.
3.  Create a specific file structure in your repository: `.github/workflows/hugo.yaml`.
4.  Paste the following content into that file:

```yaml
name: Build and deploy
on:
  push:
    branches:
      - main
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
defaults:
  run:
    shell: bash
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      DART_SASS_VERSION: 1.97.1
      GO_VERSION: 1.25.5
      HUGO_VERSION: 0.154.2
      NODE_VERSION: 24.12.0
      TZ: Europe/Oslo
    steps:
      - name: Checkout
        uses: actions/checkout@v5
        with:
          submodules: recursive
          fetch-depth: 0
      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: false
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v5
      - name: Create directory for user-specific executable files
        run: |
          mkdir -p "${HOME}/.local"
      - name: Install Dart Sass
        run: |
          curl -sLJO "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          tar -C "${HOME}/.local" -xf "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          rm "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          echo "${HOME}/.local/dart-sass" >> "${GITHUB_PATH}"
      - name: Install Hugo
        run: |
          curl -sLJO "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
          mkdir "${HOME}/.local/hugo"
          tar -C "${HOME}/.local/hugo" -xf "hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
          rm "hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
          echo "${HOME}/.local/hugo" >> "${GITHUB_PATH}"
      - name: Verify installations
        run: |
          echo "Dart Sass: $(sass --version)"
          echo "Go: $(go version)"
          echo "Hugo: $(hugo version)"
          echo "Node.js: $(node --version)"
      - name: Install Node.js dependencies
        run: |
          [[ -f package-lock.json || -f npm-shrinkwrap.json ]] && npm ci || true
      - name: Configure Git
        run: |
          git config core.quotepath false
      - name: Cache restore
        id: cache-restore
        uses: actions/cache/restore@v4
        with:
          path: ${{ runner.temp }}/hugo_cache
          key: hugo-${{ github.run_id }}
          restore-keys:
            hugo-
      - name: Build the site
        run: |
          hugo \
            --gc \
            --minify \
            --baseURL "${{ steps.pages.outputs.base_url }}/" \
            --cacheDir "${{ runner.temp }}/hugo_cache"
      - name: Cache save
        id: cache-save
        uses: actions/cache/save@v4
        with:
          path: ${{ runner.temp }}/hugo_cache
          key: ${{ steps.cache-restore.outputs.cache-primary-key }}
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```
5.  Go to your Repository Settings > Pages > Build and deployment. Select "GitHub Actions" as the source.
6.  Your site is now live!

### Option B: Neocities / Nekoweb

1.  Open your terminal in the project folder.
2.  Run the command: `hugo`.
    *   This will create a new folder named `public` containing your finished website files (`index.html`, etc.).
3.  **For Neocities:**
    *   Log in to your dashboard.
    *   Drag and drop the **contents** of the `public` folder (not the folder itself) into the file uploader.
4.  **For Nekoweb:**
    *   Log in to your dashboard.
    *   Upload the contents of the `public` folder to your site's root directory.

**Note:** Every time you add a new game, you must run `hugo` again and re-upload the new files in the `public` folder.

---

## 7. Creating Lists

Lists let you organize your games into custom collections (e.g., "Masterpieces", "Indie Gems", "Games to Play in 2026"). This site supports custom lists that appear in a dedicated Lists tab.

### Step 1: Create the Lists Data File

All your lists are defined in a single YAML file: `data/lists.yaml`. If this file doesn't exist, create it.

### Step 2: Define Your Lists

Open `data/lists.yaml` and add your lists using this format:

```yaml
- title: "Masterpieces"
  slug: "masterpieces"
  description: "Games that defined a generation for me."
  games:
    - "elden-ring"
    - "hollow-knight"

- title: "Indie Gems"
  slug: "indie-gems"
  description: "Small teams, big dreams."
  games:
    - "hollow-knight"
    - "celeste"
```

### Field Explanations

*   **title:** The display name of your list (e.g., "Masterpieces").
*   **slug:** The URL-friendly version of the title (e.g., "masterpieces"). This will be used in the URL: `/lists/masterpieces/`.
*   **description:** A short description of the list that appears at the top of the list page.
*   **games:** A list of game folder names from `content/games/`. Use the **folder name**, not the title.

### Step 3: Add Games to Your List

The `games` field contains the folder names of games you've added to `content/games/`. For example:

*   If you have `content/games/elden-ring/index.md`, use `"elden-ring"`
*   If you have `content/games/super-mario-odyssey/index.md`, use `"super-mario-odyssey"`

**Important:** The games must already exist in your `content/games/` directory, or they won't appear on the list page.

### Example: Full `data/lists.yaml`

```yaml
- title: "2026 Backlog"
  slug: "2026-backlog"
  description: "Games I plan to play this year."
  games:
    - "elden-ring"
    - "celeste"
    - "hollow-knight"

- title: "All-Time Favorites"
  slug: "favorites"
  description: "The best of the best."
  games:
    - "elden-ring"

- title: "Multiplayer Madness"
  slug: "multiplayer"
  description: "Games that are better with friends."
  games:
    - "overcooked-2"
    - "mario-kart-8"
```

### Tips

*   You can add the same game to multiple lists.
*   The order of games in the `games` array determines the display order on the list page.
*   Keep slugs lowercase and use hyphens instead of spaces (e.g., "my-list" not "My List").

---