# GitHub Deployment Commands

## After creating your GitHub repository, run these commands:

```bash
# Add GitHub remote (replace with your actual repository URL)
git remote add origin https://github.com/AlanLeAI/personal-portfolio.git

# Push to GitHub
git push -u origin main
```

## Example repository names:
- `personal-portfolio` → URL: `https://AlanLeAI.github.io/personal-portfolio`
- `AlanLeAI.github.io` → URL: `https://AlanLeAI.github.io` (special GitHub Pages repo)

## After GitHub Pages is enabled:

1. Update the README.md file to include your live URL
2. Commit and push the change:

```bash
git add README.md
git commit -m "Update README with live portfolio URL"
git push origin main
```

## Future updates:

Every time you make changes to your portfolio:

```bash
git add .
git commit -m "Update portfolio content"
git push origin main
```

GitHub Pages will automatically rebuild and deploy your site within a few minutes.
