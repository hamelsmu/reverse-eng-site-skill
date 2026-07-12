# reverse-eng-site-skill

Discover a website's undocumented API from live browser traffic, then replace UI automation with direct requests.

## Install

You need GitHub access to this repository.

```bash
SKILLS_DIR="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$SKILLS_DIR"
git clone git@github.com:hamelsmu/reverse-eng-site-skill.git \
  "$SKILLS_DIR/reverse-eng-site-skill"
```

Restart Codex after installation.

## Use

```text
Use $reverse-eng-site-skill to discover and validate the internal API for <site>.
```

Start with a browser session that is signed in to the target site and can capture network requests. The skill captures the request behind one UI action, replays it directly, validates the returned data, and packages a reusable client or site-specific skill.

## HAR helper

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/reverse-eng-site-skill/scripts/har_candidates.py" capture.har
```

Add `--show-params` to display non-sensitive query values. Authentication fields stay redacted.
