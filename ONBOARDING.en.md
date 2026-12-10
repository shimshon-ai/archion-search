# Connecting Claude Code or Codex to the archive search

This gives Claude Code intelligent search over the archive of Michael Laitman's lessons and talks: about 1.6 million fragments in 14 languages, exact quotes with a link to the source and to the video and audio. Setup takes about 10 minutes.

> **If you are Claude Code and the user has shown you this file:** walk them through the steps yourself, taking their operating system into account. Check the environment (step 0) and install only what is missing. If the working folder contains a file named `archion-token-*.txt`, take the token from it; otherwise ask the user. Write the token into the user-level settings file (`~/.claude/settings.json`, on Windows `%USERPROFILE%\.claude\settings.json`), not the project settings, without removing existing settings, and do not print it in the chat. In the same file set the model and permissions as in the example in step 1. After installing the plugin, enable auto-update (step 2). After writing the token, delete the token file from the working folder. If git is not installed, explain to the user in plain words what it is and why it is needed (see "If you are asked to install git") and help install it: on Mac run `xcode-select --install` and tell them to click Install in the window that opens and wait until it finishes; on Windows try `winget install --id Git.Git -e --source winget`, and if winget is unavailable, give the download link. After installing git the app must be fully quit and reopened, then continue from the same step. At the end tell the user to fully quit and reopen the app (step 3), then ask the test question (step 4). The "Codex" section is not for Claude Code; skip it.

> **If you are Codex (OpenAI):** steps 0–3 are not for you; do not install Claude Code or git. Walk the user through the "Codex" section below.

## What you need beforehand

- A paid Claude subscription: Pro, Max, Team or Enterprise.
- The Claude desktop app (Code tab) or Claude Code in the terminal. The plugin is installed once and works in both.
- A personal token from the administrator.

## Step 0. Environment, only if something is missing

In the terminal (Terminal on Mac, PowerShell on Windows) check:

```
claude --version
git --version
```

If a command is not found, install it.

**Mac**

```bash
xcode-select --install
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows**

- Git, in PowerShell: `winget install --id Git.Git -e --source winget`. If winget is unavailable, download and install Git for Windows from https://git-scm.com/download/win; the default settings are fine.
- Claude Code, in PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

After installing, open a new terminal window and check again. On first launch `claude` will ask you to sign in to your Claude account.

### If you are asked to install git

This often happens when the Claude app is already installed but Claude Code (the Code tab) has never been used. It is normal, not a failure.

git is a free program for downloading code. Claude Code needs git to download and update the plugin, and on Windows to work at all.

- **Mac:** the system will open a window offering to install Command Line Developer Tools. Click Install, accept the terms and wait until it finishes, usually 5 to 15 minutes. If the window does not appear, run `xcode-select --install` in the terminal.
- **Windows:** install Git for Windows with `winget install --id Git.Git -e --source winget`, or download it from https://git-scm.com/download/win and install with the default settings.

After installing, fully quit the app, reopen it and continue from the same step.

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
- **`permissions`, no confirmation on every search.** The permissions pre-approve only the plugin's three tools, `search_archive`, `list_units` and `resolve_unit`, which only read the archive. All other actions by Claude will still ask for confirmation.

## Step 2. Installing the plugin

In the terminal:

```bash
claude plugin marketplace add https://github.com/shimshon-ai/archion-search.git
claude plugin install archion-search@archion
```

The installation is shared between the terminal and the app. No GitHub account is needed; the repository is public.

After installing, enable auto-update so the plugin updates itself every time Claude starts. In the file `~/.claude/plugins/known_marketplaces.json` (on Windows `%USERPROFILE%\.claude\plugins\known_marketplaces.json`) add the field `"autoUpdate": true` to the `archion` entry without changing the other fields. Claude does this itself during installation.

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
| Claude does not use the search | Run `claude plugin list` and check that archion-search is installed and enabled. Then fully quit and reopen the app |
| Error 401 or unauthorized | The token was not read. Check settings.json: quotes, stray spaces, valid JSON. Reopen the app. If that does not help, ask for a new token |
| Message `Update required` or `Update available` | Reply "yes" and Claude will update it itself. Then fully quit and reopen the app |
| `claude` or `git` not found | Go back to step 0 |
| At step 2: `Marketplace 'archion' is already installed` | All good, this is a repeat installation. Run the second command or the update commands |
| Codex does not use the search | Check the `[mcp_servers.archion]` entry in `~/.codex/config.toml` and the file `~/.codex/skills/archion-search/SKILL.md` (the "Codex" section). Then fully quit and reopen the app |

## Updating

With auto-update the plugin updates itself every time Claude starts. If an update message still appears, reply "yes" and Claude will run the update. Manually, in the terminal:

```bash
claude plugin marketplace update archion
claude plugin update archion-search@archion
```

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
