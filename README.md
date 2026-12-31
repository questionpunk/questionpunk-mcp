<!-- mcp-name: io.github.questionpunk/questionpunk -->

<img src="assets/logo.png" alt="QuestionPunk logo" width="80">

# QuestionPunk MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server for [QuestionPunk](https://www.questionpunk.com), a survey and AI interview platform. Connect Claude, ChatGPT, Claude Code, Codex, Cursor, VS Code or Gemini CLI, then ask it to draft a study, edit the questions, publish it and read the responses.

The server is hosted, so there is nothing to install. This repository holds the setup steps, the tool list and the registry files. It does not contain the server's source code.

| | |
|---|---|
| Endpoint | `https://app.questionpunk.com/api/v1` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with PKCE and automatic client registration. No API key. |
| Cost | Connecting is free on every plan. Your plan's limits apply. |
| MCP Registry | `io.github.questionpunk/questionpunk` |
| Setup and support | [mcp.questionpunk.com/docs](https://mcp.questionpunk.com/docs) |

## What it can do

- **Build studies.** Create a draft from a brief or a template, add, edit and reorder questions and sections, set display and skip logic, and add languages.
- **Set up AI interviews.** Add an AI interviewer that asks follow-up questions by text or voice.
- **Publish when you ask.** Publishing returns the link for participants and the link to the editor.
- **Change a published study.** Edit questions and logic without a new link, set quotas and closing dates, save a version and go back to it.
- **Read results.** Get response counts, single responses, reports, cross-tabs, scorecards, coded answers, and exports to CSV, Excel or SPSS.
- **Test a live website.** AI personas try your tasks in a real browser, and the findings come back in the chat.
- **Sync to Notion.** Send a survey's completed responses to a Notion database.

See [all the tools](docs/tools.md) and the permission each one needs.

It does not answer surveys as a participant or buy participant recruitment.

## Connect

You need a QuestionPunk account. [Create one for free](https://app.questionpunk.com?form=signUp), then follow the steps for your assistant and sign in when it asks.

### Claude (web and desktop)

Open **Customize > Connectors**, choose **Add custom connector**, name it QuestionPunk and paste the endpoint. Choose automatic registration if Claude asks how to sign in.

### ChatGPT

Open QuestionPunk in the plugin directory and connect it. Some workspaces need an administrator to allow it first.

### Claude Code

```sh
claude mcp add --transport http questionpunk https://app.questionpunk.com/api/v1
claude mcp login questionpunk
```

### Codex

```sh
codex mcp add questionpunk --url https://app.questionpunk.com/api/v1
codex mcp login questionpunk
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "questionpunk": {
      "url": "https://app.questionpunk.com/api/v1"
    }
  }
}
```

### VS Code

Run **MCP: Add Server**, choose HTTP and enter the endpoint, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "questionpunk": {
      "type": "http",
      "url": "https://app.questionpunk.com/api/v1"
    }
  }
}
```

### Gemini CLI

```sh
gemini mcp add --transport http questionpunk https://app.questionpunk.com/api/v1
```

Then run `/mcp auth questionpunk` inside Gemini CLI.

### Other assistants

Add the endpoint as a remote server that uses Streamable HTTP and OAuth. Steps for Gemini, Grok and Zed are in the [setup guide](https://mcp.questionpunk.com/docs).

### Check that it worked

Start a new conversation and ask: "Verify my QuestionPunk connection, then create an unpublished draft called Onboarding feedback." The draft appears with your other studies.

## Try it without an account

A second server, `https://mcp.questionpunk.com/start`, needs no sign-in. It has one tool, `survey_draft_link`, which turns a draft into a link that opens in QuestionPunk. There you can edit the draft and save it to an account. Anyone with the link can see the draft, so leave out sensitive details.

## Things to ask

- "Create an unpublished draft survey with five questions about onboarding."
- "Start a draft from the customer churn template and make every question required."
- "Show question 2 only to people who answered No to question 1."
- "Review my draft for leading questions and confusing branching."
- "Publish my reviewed draft and give me the link to send to participants."
- "How many completed responses so far? Compare satisfaction by plan."

## Permissions, data and credits

| Permission | What it allows |
|---|---|
| `read` | Read your studies and templates |
| `write` | Create, edit and publish studies |
| `responses:read` | Read responses, reports and exports |
| `ai` | Run QuestionPunk's own AI, which uses credits |

- You approve permissions on the consent screen. If a tool needs one you did not approve, calling it asks you to reconnect.
- Your account name and email, and the studies and results you ask for, are sent to the assistant you connected. Its provider's terms apply to that copy.
- Voice interviews use the survey owner's credits for every minute they run. AI persona tests use yours.
- To disconnect, go to **Settings > Integrations > Connected apps** in QuestionPunk. This stops further access. It does not delete what the assistant already received.

## Before you rely on it

- Changes to the questions of a published study go live at once. Display logic can only be changed while the study is a draft.
- Counts and reports include every response, also unfinished and AI-generated ones, unless you ask for completed responses from real people.

## Troubleshooting

- **A tool is missing.** Refresh the connector in your assistant, then start a new conversation.
- **Sign-in expired.** Reconnect through your assistant. Never paste a token into a chat.
- **A change timed out.** Ask the assistant to read the saved study before it tries again, so you don't get a duplicate.
- **QuestionPunk is limiting requests.** Wait a minute and try again.

## Plugins and skills

These add ready-made research workflows on top of the server.

| Repository | For |
|---|---|
| [claude-plugin](https://github.com/questionpunk/claude-plugin) | Claude and Claude Code |
| [codex-plugin](https://github.com/questionpunk/codex-plugin) | Codex |
| [hermes-plugin](https://github.com/questionpunk/hermes-plugin) | Hermes Agent |
| [openclaw-plugin](https://github.com/questionpunk/openclaw-plugin) | OpenClaw |
| [muse-code-plugin](https://github.com/questionpunk/muse-code-plugin) | Muse Code (connection settings, and skills for its plugin preview) |
| [research-skills](https://github.com/questionpunk/research-skills) | Survey method skills for any coding agent, with or without QuestionPunk |

## Support and license

[Get support](https://www.questionpunk.com/support) · [Privacy and terms](https://www.questionpunk.com/legal)

The files in this repository are under the [MIT license](LICENSE). The hosted service is proprietary and covered by the QuestionPunk terms.
