# Auto-Skill Extractor

A ClawHub skill that automatically learns from your AI's work and turns repeated subagent tasks into reusable skills.

[![ClawHub](https://img.shields.io/badge/ClawHub-auto--skill--extractor-blue)](https://clawhub.ai/wahajahmed010/auto-skill-extractor)
[![Version](https://img.shields.io/badge/version-1.0.2-green)](https://clawhub.ai/wahajahmed010/auto-skill-extractor)
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

## Overview

**Auto-Skill Extractor** watches your subagents work, detects patterns worth reusing, and creates draft skills automatically.

### Key Features

- 🔍 **Auto-extraction** — Detects reusable workflows from subagent completions
- 📊 **Complexity scoring** — 0-10 score based on tool calls, error recovery, multi-domain work
- 🔄 **DRAFT lifecycle** — New skills land in `skills/auto-draft/` for evaluation
- ⬆️ **Auto-promotion** — After 3 successful uses, promotes to `skills/auto/` (ACTIVE)
- 🗑️ **Auto-archive** — Unused drafts cleaned up after 7 days
- 🔒 **Security-first** — No sensitive data persistence, configurable paths, sanitized metadata

## Security Notice

✅ **No sensitive data persisted** — Only tool counts, scores, and timestamps are stored  
✅ **Configurable workspace** — Set `AUTO_SKILL_WORKSPACE` environment variable  
✅ **Sanitized metadata** — Session IDs are hashed, transcripts are not written to disk  
✅ **Path validation** — All paths checked before file operations  
✅ **No raw trigger files** — Recommended usage uses stdin, not file-based input

## Installation

### From ClawHub (Recommended)

```bash
clawhub install auto-skill-extractor
```

### Manual Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/wahajahmed010/auto-skill-extractor.git
   cd auto-skill-extractor
   ```

2. Create required directories:
   ```bash
   mkdir -p skills/auto-draft skills/auto skills/manual
   ```

3. Set up your workspace (optional):
   ```bash
   export AUTO_SKILL_WORKSPACE=/path/to/your/workspace
   ```

## Setup

Add to your `AGENTS.md` after subagent completion:

### Recommended Pattern (stdin piping — no file on disk)

```python
import subprocess
import json

# Build trigger data (avoid putting sensitive secrets in transcript_summary)
trigger_data = {
    "completion_status": "success",
    "tool_calls": tool_call_count,
    "session_id": session_key,
    "multi_domain": True,
    "transcript_summary": brief_summary  # Keep brief, avoid secrets
}

# Pipe via stdin (no file written to disk)
result = subprocess.run(
    ["python3", "scripts/auto-skill-trigger.py"],
    input=json.dumps(trigger_data),
    capture_output=True,
    text=True
)

# Check result
if result.returncode == 0:
    output = json.loads(result.stdout)
    if output.get("action") == "extract":
        print(f"🔄 Created DRAFT skill: {output['skill_name']}")
```

### Alternative Pattern (file-based — less secure)

```python
import subprocess
import json
import os

trigger_path = "/tmp/trigger.json"
with open(trigger_path, "w") as f:
    json.dump(trigger_data, f)

result = subprocess.run(
    ["python3", "scripts/auto-skill-trigger.py", trigger_path],
    capture_output=True
)

# SECURITY: Delete trigger file immediately after use
os.remove(trigger_path)
```

## How It Works

### Step 1: Trigger Evaluation

After every subagent completion:

| Check | Must Pass |
|-------|-----------|
| Status | `success` |
| Tool calls | `≥ 3` |
| Complexity | `≥ 4` |

### Step 2: Complexity Scoring

```
Base:    tool_calls × 0.7  (max 5 pts)
          3 tools = 2 pts, 5 tools = 4 pts

Bonus:   +2  multi-domain (files + system + web)
         +2  error recovery (retry logic)
         +1  fail-then-succeed

Threshold: 4 points = extract
```

### Step 3: DRAFT Creation

```
skills/auto-draft/my-skill-abc123/
├── SKILL.md      ← Template with metadata (no raw transcript)
└── meta.json     ← Invocation tracking (sanitized)
```

### Step 4: Evaluation Period

- Use the DRAFT skill 3 times successfully
- Each use logged in `meta.json`
- After 3rd use → auto-promoted to `skills/auto/`

### Step 5: ACTIVE Status

Promoted skills are:
- Visible in `/skills auto` list
- Ready for manual completion
- Versioned and tracked

## Commands

```bash
# List active auto-skills
python3 scripts/skill-lifecycle.py list

# List drafts under evaluation
python3 scripts/skill-lifecycle.py drafts

# Process promotions and archives
python3 scripts/skill-lifecycle.py process

# Manually promote a draft
python3 scripts/skill-lifecycle.py promote my-skill-name

# Record a skill invocation
python3 scripts/skill-lifecycle.py invoke my-skill-name
```

## Configuration

Edit `scripts/auto-skill-trigger.py`:

```python
COMPLEXITY_THRESHOLD = 4    # Lower = more drafts, more curation
MAX_QUEUE_SIZE = 50         # Pending extraction limit
PROMOTE_THRESHOLD = 3       # Invocations before promotion
```

Or set via environment:

```bash
export AUTO_SKILL_WORKSPACE=/path/to/workspace
```

## Directives

- `#skill: extract` — Manually trigger from last subagent
- `#skill: force` — Force extraction (ignore thresholds)

## Safety Features

- ✅ **Collision detection** — Won't overwrite existing skills
- ✅ **Path sanitization** — `../../../etc` → blocked
- ✅ **Atomic promotion** — Copy → verify → move → delete
- ✅ **Queue limits** — Max 50 pending extractions
- ✅ **Return value checks** — Errors logged, not silent

## Directory Structure

```
skills/
├── auto-draft/     # Hidden, under evaluation
│   └── my-skill-abc123/
│       ├── SKILL.md      # Template with metadata
│       └── meta.json     # Invocation tracking
│
├── auto/           # Promoted, ready to use
│   └── my-skill/
│       └── SKILL.md
│
└── manual/         # Your hand-crafted skills
```

## Verification

Check that auto-extraction is working:

```bash
# See recent DRAFTs
ls -la skills/auto-draft/

# Check extraction queue
cat scripts/skill-extraction-queue.json

# View specific skill
cat skills/auto-draft/my-skill-abc123/SKILL.md
```

## Pitfalls

| Problem | Cause | Fix |
|---------|-------|-----|
| No DRAFTs created | Threshold too high | Lower `COMPLEXITY_THRESHOLD` |
| Too many DRAFTs | Threshold too low | Raise threshold, manually curate |
| Promotion never happens | Not using DRAFTs | Run `skill-lifecycle.py promote` manually |
| Skills not useful | Noise in extraction | Tune thresholds, review DRAFTs weekly |

## Architecture

```
Subagent completes
    ↓
auto-skill-trigger.py
    ↓
Score complexity (0-10)
    ↓
If ≥ 4: Create DRAFT
    ↓
skill-lifecycle.py
    ↓
After 3 uses: PROMOTE → skills/auto/
    ↓
After 7 days: ARCHIVE
```

## Related Projects

- [openclaw-hermes-adaptation](https://github.com/wahajahmed010/openclaw-hermes-adaptation) — Full case study and methodology
- [Hermes Agent](https://github.com/NousResearch/Hermes-Agent) — Original inspiration (Nous Research)
- [OpenClaw](https://github.com/openclaw/openclaw) — The agent framework this skill works with

## Contributing

Issues and PRs welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT — Free to use, modify, and redistribute. No attribution required.

## Author

**wahajahmed010** — [ClawHub](https://clawhub.ai/wahajahmed010) | [GitHub](https://github.com/wahajahmed010)
