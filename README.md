# OpenCode Skills

Personal custom skills for [opencode](https://github.com/anomalyco/opencode) agent.

## Available Skills

| Skill | Description |
|-------|-------------|
| [python-project-scaffolding](python-project-scaffolding/SKILL.md) | Scaffold Python projects from scratch with uv, ruff, mypy, pytest, CI, and mkdocs |

## Directory Structure

```
skills/
├── README.md
└── <skill-name>/
    └── SKILL.md
```

Each skill follows the opencode skill format with frontmatter metadata and structured workflow documentation.

## Usage

Clone this repo into `~/.config/opencode/skills/<skill-name>/` to make skills available to opencode:

```bash
git clone https://github.com/waliwuao/skills.git /tmp/skills
cp -r /tmp/skills/<skill-name> ~/.config/opencode/skills/
```

Or symlink individual skills:

```bash
ln -s $(pwd)/<skill-name> ~/.config/opencode/skills/<skill-name>
```
