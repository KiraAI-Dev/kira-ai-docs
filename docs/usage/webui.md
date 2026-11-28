# WebUI Usage Guide

KiraAI WebUI is the administration panel for configuring and operating an instance. It provides a guided first-run setup as well as management for providers, adapters, personas, plugins, sessions, and logs.

## Open WebUI

Start KiraAI, then open the address printed in the startup log. With the default configuration, WebUI listens on port `5267`:

```text
http://127.0.0.1:5267
```

The listening host and port are stored in `data/webui.json`; the defaults are `0.0.0.0` and `5267`. When accessing an instance through a LAN address or reverse proxy, use the corresponding address shown in the log.

WebUI is protected by an access token by default. A newly generated token is printed in the terminal only once, after it has been saved successfully; later starts do not print it again. Enter that token on the login page, or find it in the `access_token` field of `data/webui.json`. Keep the token private: it grants administrative access to the instance. Do not disable WebUI authentication for a network-accessible deployment.

## First-run setup

The onboarding flow appears the first time WebUI is opened. Complete the steps in this order:

1. Add a provider and at least one LLM model.
2. Select the default models in **Configuration**.
3. Create or select a persona.
4. Add and enable a chat-platform adapter.

Use the **Logs** page to confirm that the provider and adapter connect successfully. Detailed setup instructions are available in [Provider Configuration](/configuration/provider) and [Adapter Configuration](/configuration/adapter/qq).

## Main pages

| Page | What you can do |
| --- | --- |
| **Overview** | Inspect service status and dashboard widgets supplied by plugins. |
| **Providers** | Add providers, configure models, and run supported model health checks. |
| **Adapters** | Configure and enable connections to chat platforms. |
| **Personas** | Create and manage the personas used by conversations. |
| **WebChat** | Talk directly with your AI digital life using text, images, and files. |
| **Stickers** | Manage the local sticker library. |
| **Configuration** | Set system-wide options, including model defaults and network-related settings. |
| **Add-ons** | Manage plugins, the plugin store, MCP servers, Skills, subagent presets, and session scopes. |
| **Sessions** | Inspect message history and LLM context, and manage session details, reply models, and capability overrides. |
| **Logs** | Review runtime output and diagnose connection or configuration errors. |
| **Settings** | Manage WebUI settings and instance data operations exposed by the application. |

The language selector at the bottom of the sidebar switches the WebUI language between English and Chinese. Plugin pages may also provide their own localized labels.

## Navigation and saving configuration

The sidebar supports custom groups, ordering with drag handles, item visibility, and icon navigation when collapsed. Group expansion state is retained. The default group cannot be deleted.

Press `Ctrl+K` (`⌘K` on macOS) to open quick navigation and search visible sidebar pages, groups, or routes. Use the arrow keys to select, Enter to open, and Esc to close. A search entry is also available in the header.

When **Configuration** has unsaved changes, navigating away offers **Save and leave**, **Leave without saving**, or **Stay on this page**. Failed saves keep you on the page. Save configuration before refreshing or closing the browser.

## WebChat

Use **WebChat** to talk directly with your AI digital life without connecting an external chat platform. Before the first message, set your nickname, the peer nickname, and the chat description, and configure a default LLM and persona.

It supports text, images, and files. Replies use the existing plugins, Agent, and delivery pipeline. Each input permits up to 16000 characters and 10 attachments, with a combined attachment size of 20 MiB.

Chat settings control file tools and command execution separately. File tools are enabled by default, while command execution is disabled. Enable permissions as needed. Successful submission means the input was accepted; the model reply appears later in the message list.

The application-owned `webchat` adapter provides this feature using SID `webchat:dm:admin`. Do not create an ordinary adapter instance with the same name. Display records live in `data/webchat/webchat.db` and media in `data/webchat/media/`.

**Delete chat history** removes only WebChat's own archive and media. Chat settings and the session's LLM context remain. To reset model context, clear it separately in Sessions.

Right-click a message, or long-press it on a touchscreen, to copy it, quote it in a reply, or delete it. Deleting one message reclaims attachments that are no longer used, while preserving LLM context and existing quotes in other messages. Deletion cannot be undone. Quoting attaches the selected message's reference to your new input.

Chat messages support Markdown and KaTeX math, including `$$...$$` display formulas.

## Storage usage and manual cleanup

Open **Settings → Storage** to inspect instance usage, directory details, and cleanable sizes and counts by category. Cleanup requires confirmation and cannot be undone.

| Category | Cleanup scope and retained data |
| --- | --- |
| Image description cache | Removes generated descriptions while keeping original images and stickers. Recognition may call a model again. Database space becomes reusable, but the file may not shrink. |
| Message history attachments | Choose 7, 30, or 90 days, with 30 as the default. Cleanup uses attachment modification time and retains text records and images in session context. Deleted attachments can no longer be opened from history. |
| Historical logs | Removes rotated logs while keeping the active log. |
| Update packages | Removes update ZIPs older than 24 hours while keeping installed files, rollback backups, and recovery logs. Cleanup is unavailable during updates. |
| Temporary files | Removes files in `data/temp/` that have not been created or modified in the last 24 hours. Older files still used by tasks may also be affected. |

Manual attachment cleanup differs from [automatic message history cleanup](../configuration/memory#history-cleanup): it can remove attachments still referenced by retained history text, whereas automatic cleanup applies history retention and reclaims unreferenced media.

## Session history and LLM context

Session details separate **Message History** from **LLM Context**. History shows actual structured incoming and outgoing messages, media, and replies; context shows the chunks sent to the model.

They have independent retention. Trimming or clearing context does not delete chat history. Context counts in session lists refer to chunks; history counts refer to archive records. See [Memory Settings](../configuration/memory) for age and count limits.

## Persona reference images and scenario rules

Personas can define global, private-chat, and group-chat rules. Prompt construction combines global rules with the current scenario's rules. Each persona can also manage its own selfie reference image; switching personas selects the corresponding image.

Keep general behavior rules in the persona. The default chat plugin's group-chat prompt can still supply additional group environment instructions.

## Safe operation

- Save a configuration change before enabling the related provider, adapter, MCP server, or plugin.
- Treat plugin packages, Skills archives, MCP server definitions, and provider endpoints as trusted-code or trusted-service inputs. Review their source and permissions before adding them.
- If a change does not take effect, refresh the relevant list, review **Logs**, and verify that the corresponding item is enabled.
- Back up the `data/` directory before upgrades or large configuration changes.

## WebUI 503

At startup, KiraAI checks for the frontend build in `data/dist/`. If it is missing or its version does not match, KiraAI tries to download `dist.zip` from the matching GitHub Release. If no usable build is available, opening the WebUI returns HTTP 503. Check the startup log for download or extraction errors. For a source checkout, you can build the frontend locally using Node.js 20+ and start KiraAI with that build. Run the following from the repository root.

```bash
cd webui/frontend
npm ci
npm run build
cd ../..
python main.py --webui-dir webui/static/dist --ignore-webui-version-check
```

## Troubleshooting

| Symptom | Check |
| --- | --- |
| WebUI cannot be opened | Confirm that KiraAI is running, then check the host and port in the startup log and `data/webui.json`. |
| The login page rejects the token | Read `access_token` in `data/webui.json`, or update it through **Settings** while logged in; do not reuse a token from another instance. |
| A page shows no data | Ensure onboarding is complete, refresh the page, and check **Logs** for backend errors. |
| A remote device cannot connect | Confirm the configured host, firewall and reverse-proxy settings, then use the LAN address printed at startup. Keep authentication enabled. |
