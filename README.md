

￼


￼ ￼ ￼



A quiet mind. A thousand ideas. A world of things to build.
I turn imagination into experiments, apps, games, and websites.


￼

> PLAYER_PROFILE
An imaginative, AI-assisted developer who enjoys exploring what AI can do and using it as a creative tool. I’m always thinking of new concepts and turning ideas into apps, game experiences, and websites. I build for fun, curiosity, learning, and the satisfaction of making an idea real.

PLAYER DATA
CURRENT BUILD
Codename
THE SILENT ENGINEER
Developer type
AI-ASSISTED CREATOR
Main quests
Game apps · Websites · Software ideas
Approach
Imagine → Experiment → Build → Improve
Repository style
Public showcases + private work-in-progress

> ATTRIBUTE_MATRIX

ATTRIBUTE
DESCRIPTION
🔴 IMAGINATION
Constantly generating concepts and possibilities
🩸 AI SENSE
Exploring AI and applying it to the creative process
⚙️ ENGINEERING
Turning ideas into working software
🎮 GAMECRAFT
Building game apps and interactive experiences
🌐 WEBCRAFT
Creating websites and experimenting with the web
🧪 EXPERIMENTATION
Learning by making, testing, and refining

> CURRENT_QUESTS
🕹️ Creating game apps and interactive ideas.
🌐 Building websites and experimenting with new designs.
🤖 Exploring AI-assisted development and creative workflows.
⚙️ Learning new tools and finding better ways to bring concepts to life.
> INVENTORY / TECH I EXPLORE


￼ ￼ ￼ ￼ ￼ ￼ ￼ ￼

> PROJECT_ARCHIVE

SLOT
PROJECT TYPE
STATUS
01
🎮 Game applications
BUILDING
02
🌐 Websites
EXPERIMENTING
03
⚙️ Software concepts
IDEA → PROTOTYPE

Some repositories are kept private while projects are being developed to help protect original work. Public repositories are where I choose to share selected projects, experiments, and learning.

> PLAYER_STATS

￼ ￼


￼


￼

> SECRET_LEVEL

  __________________________________________
 /                                          \
 |  SYSTEM MESSAGE:                         |
 |                                          |
 |  Not every idea needs an audience.       |
 |  Some ideas need time to become real.    |
 |                                          |
 |  [ THINK ]  [ BUILD ]  [ REPEAT ]        |
 \__________________________________________/
THE NEXT IDEA IS LOADING...
￼
￼
THE SILENT ENGINEER · Built with curiosity, creativity, and code.

OPTIONAL: animated contribution snake
GitHub README files cannot run custom scripts by themselves. To show an animated contribution snake, add this workflow as .github/workflows/snake.yml in the same profile repository. Replace YOUR_GITHUB_USERNAME with your username, commit it, then enable GitHub Actions for the repository.
name: Generate contribution snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Generate snake
        uses: Platane/snk@v3
        with:
          github_user_name: YOUR_GITHUB_USERNAME
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=DC143C

      - name: Publish to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
After the workflow runs successfully, add this where you want the snake to appear in the README:
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME/output/github-contribution-grid-snake-dark.svg">
    <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME/output/github-contribution-grid-snake.svg">
  </picture>
</div>
