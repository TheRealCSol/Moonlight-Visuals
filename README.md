# moonlight visuals 

zero dependency animated dark-mode visual driven by your GitHub contribution graph. ୧(＾ 〰 ＾)୨

### Themes

| Theme | Visual |
| :--- | :--- |
| **`tsukiyo`** | Real-time lunar phase, soft rain, and commit-driven water ripples |
| **`astrolabe`** | 52-week contribution star chart with streak constellations |
| **`starfall`** | Shooting stars tinted by daily commit rarity (slate, violet, rare gold) |
| **`ridgeline`** | Layered monochrome commit topography |

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealCSol/TheRealCSol/main/assets/tsukiyo.svg" width="100%" alt="tsukiyo preview" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/TheRealCSol/TheRealCSol/main/assets/astrolabe.svg" width="100%" alt="astrolabe preview" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/TheRealCSol/TheRealCSol/main/assets/starfall.svg" width="100%" alt="starfall preview" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/TheRealCSol/TheRealCSol/main/assets/ridgeline.svg" width="100%" alt="ridgeline preview" />
</p>

### Usage

Create `.github/workflows/tsukiyo.yml` in your profile repository:

```yaml
name: Update Moonlight Visuals 

on:
  schedule:
    - cron: "0 */6 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: TheRealCSol/Moonlight-Visuals@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add assets/*.svg
          git diff --staged --quiet || (git commit -m "chore: update visuals" && git push)
```
