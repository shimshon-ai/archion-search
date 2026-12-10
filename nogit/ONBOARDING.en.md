# Connecting Claude Code or Codex to the archive search

This gives Claude Code intelligent search over the archive of Michael Laitman's lessons and talks: about 1.6 million fragments in 14 languages, exact quotes with a link to the source and to the video and audio. Setup takes a few minutes and does not need git.

> **If you are Claude Code and the user has shown you this file:** walk them through the steps yourself, taking their operating system into account. Do not install anything on the system: neither git nor the terminal version of Claude Code is needed for this. Run the plugin commands with the same Claude Code program you are running in right now: its path is in the environment variable `CLAUDE_CODE_EXECPATH` (in bash and zsh that is `"$CLAUDE_CODE_EXECPATH"`, in PowerShell `& $env:CLAUDE_CODE_EXECPATH`). Do not use the `claude` command from PATH when the variable is set: the computer may have an old version installed. Check the version (step 0). If the working folder contains a file named `archion-token-*.txt`, take the token from it; otherwise ask the user. Write the token into the user-level settings file (`~/.claude/settings.json`, on Windows `%USERPROFILE%\.claude\settings.json`), not the project settings, without removing existing settings, and do not print it in the chat. In the same file set the model and the permission as in the example in step 1. Install the plugin with the two commands (step 2) and make sure from their output that both succeeded. After writing the token, delete the token file from the working folder. If the `archion-search` plugin is already installed and the search works, do not reinstall anything. At the end tell the user to fully quit and reopen the app (step 3), then ask the test question (step 4). The "Codex" section is not for Claude Code; skip it.

> **If you are Codex (OpenAI):** steps 0–3 are not for you; do not install Claude Code or git. Walk the user through the "Codex" section below.

## What you need beforehand

- A paid Claude subscription: Pro, Max, Team or Enterprise.
- The Claude desktop app (Code tab) or Claude Code in the terminal, with Claude Code version 2.1.224 or newer. The plugin is installed once and works in both.
- A personal token from the administrator.

## Step 0. Version

Installation without git works in Claude Code starting from version 2.1.224. Check:

```bash
"$CLAUDE_CODE_EXECPATH" --version
```

In PowerShell: `& $env:CLAUDE_CODE_EXECPATH --version`. In a regular terminal, outside Claude Code: `claude --version`.

If the version is older, update the Claude app (it updates itself; quitting and reopening it is enough) or run `claude update` in the terminal, then start over.

Git is not needed on Mac or on Windows. If Claude asked you to install it before, this connection no longer requires it.

## Step 1. Token

The token goes into the Claude Code settings file, not into a terminal environment variable. An app opened from the Dock or the Start menu does not see variables from `.zshrc` or from the terminal.

Where the file is:

- Mac: `~/.claude/settings.json`
- Windows: `%USERPROFILE%\.claude\settings.json`

Add the `env` key to it. If the file already exists, add the key without removing what is already there.

```json
{
  "env": {
    "ARCHION_MCP_TOKEN": "your-token"
  },
  "model": "claude-opus-5-5",
  "permissions": {
    "allow": [
      "mcp__plugin_archion-search_archion"
    ]
  }
}
```

The token is personal: do not forward it, do not keep it in shared documents and do not commit it to git.

Two extra lines in the example improve the experience:

- **`model`, the Opus 5.5 model.** Searching the archive is work in several rounds: formulate, check, rephrase, select. A strong model does it noticeably better. This setting makes Opus 5.5 the default model in all conversations. Opus uses up the subscription limit faster; you can keep the default model and pick Opus 5.5 in the model switcher only for searching.
- **`permissions`, no confirmation on every search.** The permission pre-approves only the plugin's three tools, `search_archive`, `list_units` and `resolve_unit`, which only read the archive. All other actions by Claude will still ask for confirmation.

## Step 2. Installing the plugin

Two commands. The first connects the source by its address, the second downloads the plugin from it.

Mac and Linux:

```bash
"$CLAUDE_CODE_EXECPATH" plugin marketplace add https://raw.githubusercontent.com/shimshon-ai/archion-search/main/nogit/marketplace.json
"$CLAUDE_CODE_EXECPATH" plugin install archion-search@archion
```

Windows, PowerShell:

```powershell
& $env:CLAUDE_CODE_EXECPATH plugin marketplace add https://raw.githubusercontent.com/shimshon-ai/archion-search/main/nogit/marketplace.json
& $env:CLAUDE_CODE_EXECPATH plugin install archion-search@archion
```

If you are installing it yourself in a regular terminal, outside Claude Code, write `claude` instead of the variable.

Each command replies with a ✔ line: `Successfully` on first installation, `already` on a repeat. A ✘ line means an error; see Troubleshooting. The installation is shared between the terminal and the app. No GitHub account is needed; the source is public.

## Step 3. Fully quit and reopen

The plugin and the token are loaded only on a fresh start. Closing the window is not enough.

- **Mac:** in the Claude menu choose Quit Claude or press Cmd+Q, then open it again.
- **Windows:** right-click the Claude icon in the notification area and choose Quit. If there is no icon, end the Claude process in Task Manager. Then open it again.
- **Terminal:** leave Claude Code with `/exit` and run `claude` again.

## Step 4. Check

In a new conversation write:

> Find fragments in the archive about why success does not bring fulfillment

This is what success looks like: Claude calls `search_archive` two to four times and rephrases the query between calls. The answer contains several fragments. Each has a verbatim quote, the title and date of the talk, a link to kabbalahmedia.info and a line on why it was chosen. At the end it says what was discarded.

If the permission from step 1 is in place, Claude will not ask for confirmation to search. If the prompt still appears, check the `permissions` line in settings.json.

## Codex

*This section is only for Codex. If you are Claude Code, skip it: your steps are 0–4 above.*

In Codex (in the app, in the terminal or in an editor) two things are set up: the connection to the search server and the search methodology. Claude Code and git are not needed. You need Codex and a personal token.

The Codex settings folder is `~/.codex` (Windows: `%USERPROFILE%\.codex`; if the `CODEX_HOME` variable is set, that folder). If writing to this folder or downloading needs permission, explain to the user why and ask them to confirm.

**1. Token.** Take it from the `archion-token-*.txt` file in the working folder; otherwise ask the user. Do not print it in the chat. If there is no file and `config.toml` already has an entry for our server with a token, keep that token.

**2. Server connection.** Add this entry to `config.toml` in the settings folder, keeping everything else. If a `[mcp_servers.archion]` entry already exists, replace it. If our server (`ai.kabacademy.com/archion-mcp`) is recorded under another name, do not add a second one: fix that entry.

```toml
[mcp_servers.archion]
url = "https://ai.kabacademy.com/archion-mcp/mcp"
http_headers = { "Authorization" = "Bearer your-token" }
```

The token goes straight into the file: an app opened from the Dock or the Start menu does not see variables from the terminal. Do not install the plugin from step 2 in Codex: the server address in it is written with variables, and Codex does not expand them.

**3. Methodology.** Download its file into the Codex skills folder. Mac and Linux:

```bash
mkdir -p ~/.codex/skills/archion-search
curl -fsSL https://raw.githubusercontent.com/shimshon-ai/archion-search/main/plugin/skills/archion-search/SKILL.md -o ~/.codex/skills/archion-search/SKILL.md
```

Windows, in PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\archion-search" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/shimshon-ai/archion-search/main/plugin/skills/archion-search/SKILL.md -OutFile "$env:USERPROFILE\.codex\skills\archion-search\SKILL.md" -UseBasicParsing
```

Check that the downloaded file contains a `skill_version:` line. If archion-search is already in your skills list in another folder (a project folder, a plugin), do not make a second copy: download the file over each existing one. Otherwise Codex will see two methodologies of different versions.

**4. Finish.** Delete the token file from the working folder. Tell the user to fully quit the app, not just close the window (in the terminal, exit Codex), reopen it and ask the check question from step 4 in a new conversation. Success looks the same: two to four calls to `search_archive` with reformulations, fragments with quotes and links.

In Codex the methodology is updated by the same download (item 3). When a new version comes out, the server itself will send a notice with the steps for Codex.

## Troubleshooting

| What you see | What to do |
|---|---|
| Claude does not use the search | Ask Claude to run `"$CLAUDE_CODE_EXECPATH" plugin list` and check that archion-search is installed and enabled. Then fully quit and reopen the app |
| Error 401 or unauthorized | The token was not read. Check settings.json: quotes, stray spaces, valid JSON. Reopen the app. If that does not help, ask for a new token |
| Message `Update required` or `Update available` | Reply "yes" and Claude will update it itself. Then fully quit and reopen the app |
| At step 2: `Invalid marketplace schema from URL: plugins.0.source: Invalid input` | The command was run by an old version of Claude Code, which cannot install a plugin from a zip file. Go back to step 0 and run the commands through `CLAUDE_CODE_EXECPATH`, not through `claude` |
| At step 2: `Cannot add marketplace "archion": its source doesn't match…` | You already have the earlier source connected, through git, and the plugin is installed. Nothing needs changing: go to step 4 |
| At step 2: `already on disk` or `already installed` | This is a repeat installation, all good |
| Codex does not use the search | Check the `[mcp_servers.archion]` entry in `~/.codex/config.toml` and the file `~/.codex/skills/archion-search/SKILL.md` (the "Codex" section). Then fully quit and reopen the app |

## Updating

When a new version comes out, the search server says so in its reply and Claude offers to update. Reply "yes". Manually:

```bash
"$CLAUDE_CODE_EXECPATH" plugin marketplace update archion
"$CLAUDE_CODE_EXECPATH" plugin update archion-search@archion
```

In PowerShell write `& $env:CLAUDE_CODE_EXECPATH` instead of `"$CLAUDE_CODE_EXECPATH"`.

After updating, fully quit and reopen the app.

## Tips

- You can ask in any language. Searching in Hebrew often finds the most precise wording, because it is the original language.
- To get the files, ask "give me the files too", and Claude will return links to the video and audio of the talk.
- The limit is 30 requests per minute per user.
- The server keeps a log of search queries with the user name for quality control. Do not put other people's personal data into queries.
- Support: support@shimshon.ai

---

## How it works

The plugin installs two things. The first is a connection to our MCP server: it searches the archive of Michael Laitman's talks (about 1.6 million fragments) with the tools `search_archive` and `resolve_unit`, and when only the period is known it lists the recordings for a date range (`list_units`). The second is the method Claude follows when searching: it expands the query, evaluates the results, rephrases, searches in Hebrew when needed and selects the best fragments. The keys to the database live only on the server; your token is just a pass to it.
