#!/bin/bash
# ==============================================
# Skill: deploy-bakery-site
# Purpose: Build and deploy your bakery website to GitHub Pages
# Author: <your name>
# ==============================================

# Usage:
#   deploy-bakery-site <repo> <branch>
# Example:
#   deploy-bakery-site yourusername/bakery-website main

REPO=$1
BRANCH=$2

if [ -z "$REPO" ] || [ -z "$BRANCH" ]; then
  echo "Usage: deploy-bakery-site <repo> <branch>"
  echo "Example: deploy-bakery-site yourusername/bakery-website main"
  exit 1
fi

echo "🚀 Deploying bakery site to GitHub Pages..."
TMP_DIR=$(mktemp -d)
cd $TMP_DIR || exit

# Clone repo
git clone "https://github.com/$REPO.git"
cd "$(basename "$REPO")" || exit

# Optional: build step (uncomment if your site has a build process)
# echo "🔧 Building site..."
# npm install && npm run build

# Create/update deployment branch
git checkout -B $BRANCH

# Commit and push all website files
git add .
git commit -m "🍰 Site updated on $(date)"
git push origin $BRANCH

# Enable GitHub Pages automatically (requires GitHub CLI)
if command -v gh &> /dev/null
then
  gh repo edit "$REPO" --enable-pages --public
  echo "🌐 GitHub Pages enabled for $REPO"
else
  echo "⚠️ GitHub CLI not found — please enable Pages manually in repo settings."
fi

echo "✅ Deployment complete!"
Automatically deploys your bakery website to GitHub Pages.
Includes optional build steps for static site generators or frameworks.
$SUPERPOWERS_SKILLS_ROOT/skills/github-tools/deploy-bakery-site/skill.sh yourusername/bakery-website main
$SUPERPOWERS_SKILLS_ROOT/skills/github-tools/deploy-bakery-site/skill.sh yourusername/bakery-website main
