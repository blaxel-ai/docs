---
title: "bl skills"
slug: bl_skills
---
## bl skills

Manage Blaxel skills for coding agents

### Synopsis

Manage the Blaxel agent skills installed for your coding agents.

Skills are installed only when you ask: with bl setup or bl skills install.
Once they are, ordinary bl commands and bl mcp check for a newer verified
skills bundle at most every six hours, and update them only where they are
already installed. Turn this off with bl skills autoupdate off, or with
BL_INSTALL_SKILLS=false; CI is skipped.

To uninstall, delete the blaxel-* folders in ~/.agents/skills and the matching
links in each coding agent's skills folder (for example ~/.claude/skills), then
remove the blaxel-* entries from ~/.agents/.skill-lock.json. Updates and CLI
upgrades do not bring back skills that are not installed. The update state
stays in ~/.blaxel/skills.

### Options

```
  -h, --help   help for skills
```

### Options inherited from parent commands

```
  -o, --output string          Output format. One of: pretty,yaml,json,table
      --skip-version-warning   Skip version warning
  -u, --utc                    Enable UTC timezone
  -v, --verbose                Enable verbose output
  -w, --workspace string       Specify the workspace name
```

### SEE ALSO

* [bl](/cli-reference/commands/bl)	 - Blaxel CLI - manage and deploy AI agents, sandboxes, and resources
* [bl skills autoupdate](/cli-reference/commands/bl_skills_autoupdate)	 - Save this machine's automatic skills update preference
* [bl skills install](/cli-reference/commands/bl_skills_install)	 - Install or refresh Blaxel skills for coding agents
* [bl skills status](/cli-reference/commands/bl_skills_status)	 - Show skills revisions, update checks, skips and failures
* [bl skills update](/cli-reference/commands/bl_skills_update)	 - Refresh skills from the compatible verified release bundle

