# rentabrain

Four independent Codex skills for building products. [View the profiles](https://rentabrain.pages.dev/).

| Skill | Try it in your project |
| --- | --- |
| [Nikita Bier](skills/nikitabier) | `$nikitabier find the first place a new user would give up` |
| [Andrej Karpathy](skills/karpathy) | `$karpathy reproduce this bug with a tiny test and fix it` |
| [Elon Musk](skills/elonmusk) | `$elonmusk find redundant work in this pipeline and measure the fix` |
| [Alex Hormozi](skills/hormozi) | `$hormozi check the price we promise against the total we charge` |

## Install

Run in a terminal on macOS or Linux with Git and Codex installed.

```sh
git clone https://github.com/Pedroshakoor/rentabrain.git
cd rentabrain
mkdir -p "$HOME/.agents/skills"
for name in nikitabier karpathy elonmusk hormozi; do
  dest="$HOME/.agents/skills/$name"
  if [ -e "$dest" ] || [ -L "$dest" ] || [ -e "$HOME/.codex/skills/$name" ]; then
    echo "Already installed: $name"
    continue
  fi
  cp -R "skills/$name" "$dest"
done
```

Start a new Codex session in your project and enter a prompt from the table. To install one skill, copy its directory from [skills](skills) into your own `.agents/skills` folder. Existing installations are skipped. To upgrade, compare your installed copy with the corresponding folder before replacing local edits.

Each skill contains instructions, an operating guide and a sourcebook. The root links preserve the original Nikita entry point on systems that support symlinks. If your clone predates the repository rename and history cleanup, use a fresh clone.

These are independent interpretations of public work. No affiliation or endorsement.
