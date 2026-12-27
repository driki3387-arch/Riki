#!/usr/bin/env bash
set -euo pipefail

# Riki Reel Studio - All 5 GitHub repos in one repo using Git Submodules
# Usage:
#   chmod +x setup.sh
#   ./setup.sh https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git

REPO_URL="${1:-}"
PROJECT_DIR="${2:-riki-reel-studio}"

if [[ -z "$REPO_URL" ]]; then
  echo "Usage: ./setup.sh https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git [folder_name]"
  exit 1
fi

echo "==> Creating project folder: $PROJECT_DIR"
mkdir -p "$PROJECT_DIR"
cd "$PROJECT_DIR"

echo "==> Initializing Git repository..."
git init -b main

echo "==> Adding all 5 repos as submodules..."
git submodule add https://github.com/heygen-com/hyperframes.git tools/hyperframes
git submodule add https://github.com/FFmpeg/FFmpeg.git tools/FFmpeg
git submodule add https://github.com/openai/whisper.git tools/whisper
git submodule add https://github.com/CloudAI-X/threejs-skills.git tools/threejs-skills
git submodule add https://github.com/Leonxlnx/earshot.git tools/earshot

echo "==> Creating starter README.md..."
cat << 'EOF' > README.md
# Riki Reel Studio

All 5 motion-graphics & AI reel creation tools linked in one lightweight GitHub repository using **Git Submodules**.

## Included Tools
| Folder | Repo | Purpose |
| --- | --- | --- |
| `tools/hyperframes` | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | HTML/GSAP video & reel rendering engine |
| `tools/FFmpeg` | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | Audio/video processing, trimming & mixing |
| `tools/whisper` | [openai/whisper](https://github.com/openai/whisper) | Speech-to-text & caption sync |
| `tools/threejs-skills` | [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) | 3D visuals & shader skill pack |
| `tools/earshot` | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | CPU-only SFX generator |

## Clone Everything in One Command
```bash
git clone --recurse-submodules <YOUR_REPO_URL>
```

## Update All 5 Repos Later
```bash
git submodule update --remote --merge
```
EOF

echo "==> Creating initial commit & pushing to GitHub..."
git add .gitmodules tools README.md
git commit -m "Connect all 5 reel creation repos as submodules"
git remote add origin "$REPO_URL"
git push -u origin main

echo ""
echo "Done! All 5 repos are now linked inside: $REPO_URL"

