# Installation Guide

These steps use the repository `4Cu5-creator/emitter-follower-simulator`.

## Requirements

- A current version of Chrome, Edge, Firefox or Safari
- Git, only if you use option 2

There is nothing to compile and no package to install. The page also works offline; only the web font falls back to a system font.

## Option 1: Download

1. Open the repository page on GitHub.
2. Select **Code**, then **Download ZIP**.
3. Extract the ZIP file.
4. Double-click `index.html`.

## Option 2: Git

```bash
git clone https://github.com/4Cu5-creator/emitter-follower-simulator.git
cd emitter-follower-simulator
```

Then open `index.html`:

```bash
start index.html      # Windows (Command Prompt or PowerShell)
open index.html       # macOS
xdg-open index.html   # Linux
```

## Option 3: Publish with GitHub Pages

1. In the repository, open **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then select **Save**.
4. Wait a few minutes and open `https://4Cu5-creator.github.io/emitter-follower-simulator/`.

On a free GitHub account, the repository must be public for GitHub Pages.

## Check that it works

1. Open the **Figure 3** tab and press **4.1 Voltage gain**.
2. With v_s = 1 Vpp, 1 kHz and β = 150, A_V should read **0.984**.

## Troubleshooting

| Problem | What to do |
|---|---|
| The browser shows code, not the page | Check that the file name ends in `.html`, not `.html.txt` |
| The page is blank | Turn on JavaScript and update the browser |
| GitHub Pages shows 404 | Check that `index.html` is in the root folder, then wait a few minutes |
| GitHub shows the source code | This is normal on github.com. Use the GitHub Pages link or open the file locally |
