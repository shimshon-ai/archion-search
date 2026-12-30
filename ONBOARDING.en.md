# Connecting Claude Code or Codex to the archive search

This gives Claude Code or Codex intelligent search over the archive of Michael Laitman's lessons and talks: about 1.6 million passages in 14 languages, exact quotes with a link to the source and to the video and audio. Setup takes a few minutes and does not need git. You sign in through Google, with the email address that was given access.

> **If you are Claude Code and the user has shown you this file:** walk them through the steps yourself, taking their operating system into account.
>
> - Do not install anything on the system: neither git nor the terminal version of Claude Code is needed for this.
> - Run the plugin commands with the same Claude Code program you are running in right now: its path is in the environment variable `CLAUDE_CODE_EXECPATH` (in bash and zsh that is `"$CLAUDE_CODE_EXECPATH"`, in PowerShell `& $env:CLAUDE_CODE_EXECPATH`). Do not use the `claude` command from PATH when the variable is set: the computer may have an old version installed.
> - If the working folder contains a file named `archion-token-*.txt`, the person was given a token: right after step 0 follow the section "If you have a token", then continue from step 1. If there is no such file, do not ask about a token; it is not needed.
> - Do steps 0–2 yourself and make sure from the output that both commands succeeded. Only the person can quit the app and sign in (steps 3 and 4).
> - If an automatic check rejects one of the settings entries, do not work around it: go on, and tell the person which settings were not saved.
> - If the `archion-search` plugin is already installed and the search works, do not reinstall anything.
> - The "Codex" section is not for Claude Code; skip it.
>
> When you finish, tell the user in their language what you changed in the settings and what is left for them to do:
>
> 1. Fully quit the app, not just close the window, and open it again. Explain how to do that on their system (step 3).
> 2. Start a new conversation and write: Find passages in the archive about why success does not bring fulfillment
> 3. When Claude asks them to sign in, sign in through Google with the address that was given access. List what to click (step 4). If you saved a token for them, they can skip this item.

> **If you are Codex (OpenAI):** steps 0–4 are not for you; do not install Claude Code or git. Walk the user through the "Codex" section below.

## What you need beforehand for Claude Code

- A paid Claude subscription: Pro, Max, Team or Enterprise.
- The Claude desktop app (Code tab) or Claude Code in the terminal, with Claude Code version 2.1.224 or newer. The plugin is installed once and works in both.
- A Google account with the email address that was given access. If you do not have access yet, write to israelsh@kab.co.il and say which address you will sign in with.

Codex does not need a Claude subscription or the Claude app; what it needs is in the "Codex" section.

## Step 0. Version

Installation without git works in Claude Code starting from version 2.1.224. Check:

```bash
"$CLAUDE_CODE_EXECPATH" --version
```

In PowerShell: `& $env:CLAUDE_CODE_EXECPATH --version`. In a regular terminal, outside Claude Code: `claude --version`.

If the version is older, it has to be updated. The Claude app updates itself when it is fully quit and reopened (step 3); in the terminal, run `claude update`. After that the user sends Claude the link to this page again.

## Step 1. Model and permission to search

This step makes searching better and more convenient, but it is optional. Ask the user in one question whether they agree to both settings, and recommend agreeing. Save only what they agreed to. If an entry cannot be saved, go on.

The Claude Code settings file:

- Mac: `~/.claude/settings.json`
- Windows: `%USERPROFILE%\.claude\settings.json`

Add these entries without removing what is already there:

```json
{
  "model": "opus",
  "permissions": {
    "allow": [
      "mcp__plugin_archion-search_archion"
    ]
  }
}
```

- **`model`: the newest Opus model.** Searching the archive takes several rounds: formulate, check, rephrase, select. A strong model does it noticeably better. This setting makes Opus the default model in all conversations. Opus uses up the subscription limit faster; you can keep your current model and pick Opus in the model switcher only for searching.
- **`permissions`: no confirmation on every search.** The permission covers only the plugin's three tools: `search_archive`, `list_units` and `resolve_unit`. They only read the archive. Claude will still ask about all other actions, as before.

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

Each command replies with a ✔ line: `Successfully` on first installation, `already` on a repeat. The reply `already` means the plugin was installed before and has kept its earlier version: also run the two commands from the "Updating" section. A ✘ line means an error; see "Troubleshooting". The installation is shared between the terminal and the app. No GitHub account is needed; the source is public.

## Step 3. Fully quit and reopen

The plugin is loaded only on a fresh start. Closing the window is not enough.

- **Mac:** in the Claude menu choose Quit Claude or press Cmd+Q, then open it again.
- **Windows:** right-click the Claude icon near the clock and choose Quit. The icon may be hidden behind the ^ arrow. If it is not there, simply restart the computer. Then open Claude again.
- **Terminal:** leave Claude Code with `/exit` and run `claude` again.

## Step 4. First question and sign-in

In a new conversation write:

> Find passages in the archive about why success does not bring fulfillment

Claude will answer that you need to sign in once and show you these steps:

1. Type `/mcp` in the box where you write to Claude. Suggestions appear above the box: choose the top one, **mcp**.
2. The **MCP servers** window opens. Find the **archion** row (below the name it says "Provided by the archion-search plugin") and click its **Connect** button. Leave the other rows alone.
3. The archive search page opens in your browser. Click **Continue**, choose the Google account with the address that was given access, and confirm the sign-in. The Google page shows kabacademy.com: that is our site.
4. The browser shows "Authentication successful": you are signed in. The page may close by itself right away. Go back to Claude, close the **MCP servers** window with the **Done** button and write "done". Claude starts searching right away; nothing needs to be restarted.

In the terminal there is no window and there are no buttons: type `/mcp`, press Enter, choose the line with `archion`, then **Authenticate**. After signing in, go back and write "done".

This is what success looks like: Claude calls `search_archive` two to four times and rephrases the query between calls. The answer contains several passages. Each has a verbatim quote, the title and date of the talk, a link to kabbalahmedia.info and a line on why it was chosen. At the end it says what was discarded.

The sign-in lasts about ten months; then Claude will ask you to sign in again.

## If you have a token

A token is a personal key given instead of signing in through Google, for example for a shared computer. If you already have the search working with a token, it keeps working and nothing needs to change.

Save the token before installing the plugin. Take it from the `archion-token-*.txt` file in the working folder and add the `env` key to the settings file from step 1, without removing the rest:

```json
{
  "env": {
    "ARCHION_MCP_TOKEN": "your-token"
  }
}
```

Save the token in the user-level settings file, not in the project settings or terminal variables: an app opened from the Dock or the Start menu does not see those. Do not print the token in the chat. Check that it has been saved, and only then delete the token file from the working folder. If it could not be saved, keep the file and tell the person what to add and where. Then do steps 1–3 and ask the test question from step 4. Signing in through Google is not needed.

The token is personal: do not forward it, do not keep it in shared documents and do not commit it to git.

## Codex

*This section is only for Codex. If you are Claude Code, skip it: your steps are 0–4 above.*

In Codex (in the ChatGPT app or in the terminal) two things are set up: the connection to the search server and the search methodology. The person needs a Google account with the email address that was given access.

Do not install anything else on the system: no Claude Code, no git, and no second copy of Codex. The `codex` command in the terminal may be an old version or may not exist at all; that does not affect the app, which has its own Codex. The version matters only to someone who works with Codex in the terminal itself: if `codex --version` shows a version older than 0.150.0, ask them to run `codex update`.

The Codex settings folder is `~/.codex` (Windows: `%USERPROFILE%\.codex`; if the `CODEX_HOME` variable is set, that folder). If writing to this folder or downloading needs permission, explain to the user why and ask them to confirm.

**1. Server connection.** Add this entry to `config.toml` in the settings folder, keeping everything else:

```toml
[mcp_servers.archion]
url = "https://archionsearch.kabacademy.com/mcp"
```

- If our server is already there (`[mcp_servers.archion]`, or the address `ai.kabacademy.com/archion-mcp` under another name), do not add a second entry. If the existing one has a token, leave it as it is: with a valid token there is no need to sign in. If the search does not work with it, see the row about error 401 in Codex under "Troubleshooting". If it has no token, change it to match the entry above.
- If the working folder contains a file named `archion-token-*.txt`, the person was given a token instead of signing in through Google. Then the entry is as follows (replace the old one, if any):

  ```toml
  [mcp_servers.archion]
  url = "https://ai.kabacademy.com/archion-mcp/mcp"
  http_headers = { "Authorization" = "Bearer your-token" }
  ```

  Do not print the token in the chat. Delete the token file once you have checked that the token has been saved.
- Do not install the plugin from step 2 in Codex; it is made for Claude Code.

**2. Methodology.** Download its file into the Codex skills folder. Mac and Linux:

```bash
mkdir -p ~/.codex/skills/archion-search
curl -fsSL https://raw.githubusercontent.com/shimshon-ai/archion-search/main/plugin/skills/archion-search/SKILL.md -o ~/.codex/skills/archion-search/SKILL.md
```

Windows, in PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\archion-search" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/shimshon-ai/archion-search/main/plugin/skills/archion-search/SKILL.md -OutFile "$env:USERPROFILE\.codex\skills\archion-search\SKILL.md" -UseBasicParsing
```

Check that the downloaded file contains a `skill_version:` line. If archion-search is also in your skills list in another folder (a project folder, a plugin), download the file over each such copy too: Codex sees all copies, and they must be the same version.

**3. Sign-in.** The rest is done by the person. Write these steps to them in their language:

1. Fully quit the app, not just close the window, and open it again. On Mac: Cmd+Q. On Windows: quit through the app's icon near the clock; if there is no icon, restart the computer.
2. Open the app's **Settings**. On the left, under Integrations, choose **Plugins**, open the **MCPs** tab at the top of the page and click **Authenticate** in the **archion** row. If the app is set to another language, these names are translated. If there is no Plugins item, there is a separate **MCP servers** item on the left.
3. The archive search page opens in the browser. Click **Continue**, choose the Google account with the address that was given access, and confirm the sign-in. The Google page shows kabacademy.com: that is our site. When "Authentication complete" appears, you are signed in.
4. Go back to the app, start a new conversation and write: Find passages in the archive about why success does not bring fulfillment

In the terminal, instead of the first two steps of this list: exit Codex, run `codex mcp login archion`, and start Codex again after signing in. If you saved a token for them, they need only the first and the last step.

The sign-in lasts about ten months; after that, sign in again the same way.

Success looks the same as in step 4: two to four calls to `search_archive` with reformulations, passages with quotes and links.

In Codex the methodology is updated by the same download (part 2 of this section). When a new version comes out, the server itself will send a message with the steps for Codex.

## Troubleshooting

| What you see | What to do |
|---|---|
| Claude does not use the search, or there is no `archion` in the `/mcp` list | Start a new conversation: an old one may not have the search. If that does not help, the app was not fully quit: repeat step 3. If that does not help either, ask Claude to run `"$CLAUDE_CODE_EXECPATH" plugin list` and check that archion-search is installed and enabled |
| The page "This address has no access" | The wrong account was chosen. Click "Choose another account" and choose the one that was given access. If that one is refused too, write to israelsh@kab.co.il |
| The page "Sign-in was not completed" | Go back to Claude and click **Connect** again, or **Authenticate** in Codex |
| Error 401 or unauthorized, and a token is written in the settings | The token was not read or has been revoked. Ask Claude to check settings.json: quotes, stray spaces, valid JSON. Then fully quit and reopen the app (step 3). If that does not help, ask Claude to update the plugin (the "Updating" section) and remove the `ARCHION_MCP_TOKEN` entry, quit and reopen the app again, and sign in through Google (step 4) |
| Message `Update required` or `Update available` | Reply "yes" and Claude will update it itself. Then fully quit and reopen the app |
| At step 2: `Invalid marketplace schema from URL: plugins.0.source: Invalid input` | The command was run by an old version of Claude Code, which cannot install a plugin from a zip file. Go back to step 0 and run the commands through `CLAUDE_CODE_EXECPATH`, not through `claude` |
| At step 2: `Cannot add marketplace "archion": its source doesn't match…` | You already have the earlier source connected, through git, and the plugin is installed. Update it with the two commands from the "Updating" section and go to step 3 |
| At step 2: `already on disk` or `already installed` | The plugin was installed before, and the step 2 commands did not update it. Run the two commands from the "Updating" section and go to step 3 |
| Codex does not use the search | Check that you are signed in: in the app's **Settings**, open **Plugins**, then the **MCPs** tab, and find the **archion** row. If it has an **Authenticate** button, click it and sign in (the "Codex" section, part 3), then start a new conversation. If that does not help, ask Codex to check the `[mcp_servers.archion]` entry and the methodology file against the "Codex" section, then fully quit and reopen the app |
| The Codex settings have no `archion` row or no **Authenticate** button | The app was not fully quit: quit and open it once more. If that does not help, ask Codex to check the entry in `config.toml` and update the app |
| When signing in to Codex: `Dynamic client registration not supported` | Your Codex version is old. In the terminal, run `codex update`; update the app; then sign in again |
| In Codex: error 401 or unauthorized, and a token is written in `config.toml` | The token is mistyped or has been revoked. Ask Codex to check that the `[mcp_servers.archion]` entry matches the "Codex" section, part 1: the address, the quotes, the word `Bearer` before the token. Then fully quit and reopen the app. If that does not help, ask Codex to replace the entry with the new one, without a token (the "Codex" section, part 1), quit and reopen the app again, and sign in through Google (part 3) |

## Updating

When a new version comes out, the search server says so in its reply and Claude offers to update. Reply "yes".

In very old installations the token is written not in settings.json but directly in the `.mcp.json` file of the installed plugin (the `.claude/plugins` folder in the home folder). An update replaces that file, so first move such a token to settings.json (the "If you have a token" section).

To update manually:

```bash
"$CLAUDE_CODE_EXECPATH" plugin marketplace update archion
"$CLAUDE_CODE_EXECPATH" plugin update archion-search@archion
```

In PowerShell write `& $env:CLAUDE_CODE_EXECPATH` instead of `"$CLAUDE_CODE_EXECPATH"`.

If the first command replies with a ✘ line (`Failed to update marketplace`), the second command's reply `already at the latest version` cannot be trusted: the version has stayed the same. Check with `curl -fsSI` (in PowerShell `curl.exe -fsSI`) whether the source address from step 2 opens. If it does not, this is a connection failure: remove nothing and try the update again later. If it does, the earlier source is no longer available: remove it with `"$CLAUDE_CODE_EXECPATH" plugin marketplace remove archion` and do step 2 again. The token, the permissions and your other settings in settings.json are kept.

After updating, fully quit and reopen the app. You do not need to sign in again.

## Tips

- You can ask in any language. Searching in Hebrew often finds the most precise wording, because it is the original language.
- To get the files, ask "give me the files too", and Claude will return links to the video and audio of the talk.
- The limit is 30 requests per minute per user.
- The server keeps a log of search queries with the user name for quality control. Do not put other people's personal data into queries.
- Questions: israelsh@kab.co.il

---

## How it works

The plugin installs two things. The first is a connection to our MCP server: it searches the archive of Michael Laitman's talks (about 1.6 million passages) with the tools `search_archive` and `resolve_unit`, and when only the period is known it lists the recordings for a date range (`list_units`). The second is the method Claude follows when searching: it expands the query, evaluates the results, rephrases, searches in Hebrew when needed and selects the best passages.

The keys to the database live only on the server. When you sign in, Google tells the server your email address and account ID, and the server checks the address against the access list. It does not see your password, emails or files. What data is stored: https://archionsearch.kabacademy.com/privacy
