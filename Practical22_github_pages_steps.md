# Practical 22 - Deploy a static website on GitHub Pages

```bash
Steps and Git commands
# 1. Project folder (tested and optimised static website from Experiment 21)
codecarnival/
|-- index.html
|-- css/styles.min.css
`-- img/ (WebP images)

# 2. Create the repository on GitHub:   New repository -> name: codecarnival-2026 -> Public -> Create

# 3. Upload the files from Git Bash / VS Code terminal
cd codecarnival
git init
git add .
git commit -m "Initial commit: Code Carnival 2026 website"
git branch -M main
git remote add origin https://github.com/rohan0881/codecarnival-2026.git
git push -u origin main

# 4. Enable GitHub Pages
#    Repository -> Settings -> Pages -> Build and deployment
#    Source : Deploy from a branch | Branch : main /(root) -> Save

# 5. After 1-2 minutes the site is live at
#    https://rohan0881.github.io/codecarnival-2026/

# 6. Verify : open the URL, test all links and check the page on mobile and desktop
```
