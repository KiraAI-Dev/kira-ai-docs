# PluginContext API

`self.ctx` provides access to all core system services:

```python
self.ctx.config           # KiraConfig: global configuration
self.ctx.event_bus        # EventBus: event bus
self.ctx.session_mgr      # SessionManager: session management
self.ctx.adapter_mgr      # AdapterManager: adapter management
self.ctx.persona_mgr      # PersonaManager: persona management
self.ctx.provider_mgr     # ProviderManager: model provider management
self.ctx.tool_mgr         # FuncToolManager: function tool management
self.ctx.sticker_mgr      # StickerManager: sticker management
```

Additional injected services include `self.ctx.prompt_mgr`, `skills_mgr`, `mcp_mgr`, `message_history`, `image_desc_cache`, `session_buffer_mgr`, and `message_delivery`. The MCP manager may be `None`.

`sticker_mgr` is the canonical name. `sticker_manager` remains a read-only attribute alias; it is not a constructor keyword or assignment target. KiraAI creates runtime contexts; tests constructing one themselves must provide the added required services.

## Get Plugin Data Directory

```python
async def initialize(self):
    data_dir = self.ctx.get_plugin_data_dir()
    # Returns a Path object pointing to data/plugin_data/{plugin_id}/, created automatically
```

## Get LLM Client

```python
# Use the default LLM
llm = self.ctx.get_default_llm_client()

# Use the fast LLM
fast_llm = self.ctx.get_default_fast_llm_client()

# Use a specific model (provider_id:model_id format)
llm = self.ctx.get_llm_client(model_uuid=f"{provider_id}:{model_id}")
```

Use the actual `provider_id` and `model_id` from a configured model reference. `model_id` is a stable internal ID, while `ModelInfo.model_name` is the upstream request name. An old name resolves only if migration retained it as an unambiguous `legacy_ids` alias; do not construct references from display names.

Disabling a provider prevents new calls through clients obtained from its manager, including previously cached clients. Handle missing default models and unavailable providers when obtaining clients.

### Select the default LLM for a session

```python
session = await self.ctx.session_mgr.resolve_session(session_id, include_content=False)
llm = self.ctx.get_default_llm_client(session=session)
```

When a session is supplied, its `data.llm_model` override takes precedence; an unset override uses the global default. An unavailable override raises instead of silently falling back. Load stored metadata from the session manager: a `Session` attached to an incoming event may contain only routing information.

`await resolve_session(target, include_content=False)` loads only metadata for a SID or internal ID; `include_content` defaults to `True`. Passing a `Session` returns it unchanged without reloading. An unknown valid SID returns a routing object without creating a database record; an unknown internal ID raises `ValueError`.

## Running and steering agents

- `await self.ctx.run_agent(prompt, tools=...)` runs an independent agent in a fresh conversation and returns its final `LLMResponse`. When `model_group` is omitted, it uses the default LLM and raises `ValueError` if no default LLM is available. Pass tools as a `ToolSet` or a sequence of tool instances. Execution failures or a missing final reply raise `RuntimeError`.
- `self.ctx.create_agent_executor(...)` returns a `PluginAgentExecutor` for workflows that need to configure their own request, hooks, or execution settings. Start execution separately.
- `self.ctx.steer_main_agent(target, message)` queues an instruction for the next model request in the session's active IM turn. Call it from the workflow event loop. The target can be a `Session`, SID, or internal ID. `True` means the instruction was accepted. `False` means there was no unique active turn accepting instructions.

## Register plugin subagent presets

Import `SubAgentPreset` from `core.plugin` and call the async registration API during the plugin's `initialize()`. This example uses instructions without exposing tools:

```python
from core.plugin import BasePlugin, SubAgentPreset


class MyPlugin(BasePlugin):
    async def initialize(self):
        preset = await self.ctx.register_subagent(SubAgentPreset(
            name="my_plugin_reviewer",
            description="Review a draft and report specific improvements.",
            instruction_source="custom",
            instruction="Review the supplied draft. Return concise, actionable feedback.",
            max_steps=8,
            tool_mode="custom",
            tools=[],
        ))
        self.preset_id = preset["id"]
```

| Field | Behavior |
| --- | --- |
| `name`, `description` | Name and purpose; the name must be unique across all presets. |
| `instruction_source` | `persona` (default), `custom`, or `mixed`; mixed mode appends custom instructions after the persona. |
| `persona_id`, `instruction` | Persona selection and custom instructions. An unset persona uses the currently active persona. |
| `model` | Optional internal model reference in `provider_id:model_id` format. |
| `max_steps` | Maximum execution steps; the default `-1` means no step limit. |
| `tool_mode`, `tools` | `inherit` inherits tools, `exclude` removes listed tools, and `custom` selects only listed tools. `tools` accepts tool names or `BaseTool` instances. |
| `exclude_tools_from_main` | Defaults to `False`; when enabled, removes the preset's selected tools from the parent session's main-agent tool set. |
| `skills`, `enabled` | Skill names and enabled state; defaults are an empty list and `True`. |
| `scope` | `None` allows all sessions, `{"allow": [SID]}` allows only listed sessions, and `{"deny": [SID]}` excludes listed sessions. |

`BaseTool` instances are runtime bindings private to this preset rather than globally registered tools. Use `tool_mode="custom"` and supply instances in `tools` for private capabilities. Tools and Skills still respect parent-session permissions; built-in Agent tools also respect their plugin's enabled-tool configuration. To let users choose scope, add a `multi_select` field with `source="session"` to the plugin schema and convert its configuration into `scope`.

Registering the same name again from the same plugin updates settings and scope. The returned dictionary includes `id`. Plugin presets are read-only in WebUI and are not persisted as user presets. Plugin shutdown removes them; register them again during initialization after a restart. A name conflict with another preset raises `ValueError`.

Call `await self.ctx.unregister_subagent(self.preset_id)` only to withdraw a preset while the plugin remains running. It returns `False` if already absent and raises `PermissionError` for a user preset or another plugin's preset. Unregistering retains existing subagent sessions and does not interrupt running turns; later turns require the preset to be available again. Normally, no duplicate unregister call is needed in `terminate()`.

## Get Embedding Client

```python
emb = self.ctx.get_default_embedding_client()
```

## Get Another Plugin Instance

```python
other_plugin = self.ctx.get_plugin_inst("other_plugin_id")
```

## Access the Message Buffer

```python
buffer = self.ctx.get_buffer(session_id)
await self.ctx.flush_session_messages(session_id)
```

Publish only matching buffered messages when needed:

```python
published = await self.ctx.flush_session_messages(
    session_id,
    filter_fn=lambda event: not event.is_notice,
)
```

`filter_fn` is a synchronous predicate receiving a `KiraMessageEvent`. Unmatched events stay buffered. `True` means a batch was published; `False` means no messages matched. Publication does not mean the Agent has finished, and errors propagate.

## Session access and capability overrides

Since v3.0.0-rc.1, session reads, writes, and capability queries are asynchronous. Reads return independent `Session` snapshots; editing a snapshot does not persist it automatically.

```python
sessions = await self.ctx.session_mgr.get_sessions(include_content=False)
session = await self.ctx.session_mgr.get_session(session_id, ensure_session=True)
chunks = session.content
flat_messages = session.flatten_content()
await self.ctx.session_mgr.update_session(session_id, title="Updated title")
await self.ctx.session_mgr.update_session(session_id, content=chunks)
capabilities = await self.ctx.get_session_capabilities(session_id)
```

Ordinary `get_session(session_id)` does not create a session and returns `None` when missing. `include_content=False` skips loading the body, rather than indicating an empty context; do not write that snapshot's empty `content` back. Context has the shape `list[list[dict]]`.

| Old API or behavior | Current usage |
| --- | --- |
| `get_session_info()` | `await get_sessions(include_content=False)` |
| `get_session_info(sid)` | `await get_session(sid)` |
| `read_memory(sid)` / `fetch_memory(sid)` | Read `content` / call `flatten_content()` on a session snapshot |
| `update_session_info(sid, ...)` | `await update_session(sid, title=..., description=...)` |
| `write_memory(sid, chunks)` | `await update_session(sid, content=chunks)` |
| `update_memory(sid, chunk)` | Await the same method to append a turn and trim context |
| `get_memory_count(sid)` | `len(session.content)`; use `await get_session_message_counts()` for bulk counts |
| `delete_session(sid)` | Await the same method |
| Editing `chat_memory` / calling `_save_memory()` | Use session APIs; the old cache and synchronous save entry points are removed |

`update_session()` accepts `title`, `description`, `content`, and `data`. Omitted fields remain unchanged. `content` and `data` replace entire values rather than merging them.

Use `await self.ctx.session_mgr.update_session_capabilities(session_id, overrides)` for capability overrides; `None` restores global defaults. `get_effective_capabilities()` must also be awaited; plugins can normally use `ctx.get_session_capabilities()` as above.

`Session.sid` remains the routing key `adapter_name:dm|gm:target_id`. The new `internal_id` is a database identity and cannot replace the SID. See [Memory Settings](../../configuration/memory) for upgrade and storage behavior.

## Structured message history

`message_history` queries locally archived incoming and outgoing messages. It neither fetches messages from the platform nor represents LLM context.

```python
page = await self.ctx.message_history.list_messages(session_id, limit=50)
for record in page.messages:
    chain = record.chain
    linked_memory = await self.ctx.message_history.get_linked_memory(record)
    archive_json = record.to_dict()
next_cursor = page.next_cursor
```

The current stable release returns `MessageHistoryPage`, whose `messages` contains `MessageHistoryRecord` objects with a `MessageChain` in `chain`. Call `record.to_dict()` or `page.to_dict()` for JSON-safe archive snapshots; do not treat the Python return objects as dictionaries.

- `get_message(internal_message_id=...)`: retrieves one internal history ID, returning `None` when absent. You can combine `session_id`, `platform_message_id`, `self_id`, and `direction` filters; scope platform IDs to a session.
- `get_messages(...)`: paginates using the same filters; at least one filter is required.
- `list_messages(session_id, cursor=..., limit=...)`: returns records newest first by archive time and internal ID. `limit` is 1–200; continue with the same filters and `next_cursor`.
- `get_messages_by_llm_message_id(session_id, llm_message_id, ...)`: finds archives linked to a context message.
- `get_linked_memory(record)`: returns a retained linked context entry, or `None` when context was trimmed or no link exists.

Use `await self.ctx.send_message_chain(session_id, chain)` for unified delivery and history handling. The result's `history_id` is the internal archive ID, while `message_id` is the platform ID. Context uses `_extra.llm_message_id` for linking; these identities are not interchangeable.

### Search and anchor-reading APIs

```python
page = await self.ctx.message_history.search_messages(
    session_id, query="release notes", direction="incoming", limit=20,
)
if page.messages:
    context = await self.ctx.message_history.read_messages(
        session_id, message_id=page.messages[0].id, before=10, after=10,
    )
```

`search_messages()` returns `MessageHistoryPage`. All whitespace-separated terms must match, case-insensitively. `query` must contain a non-whitespace term and be at most 200 characters. Optional `author` is an exact author ID; `direction` is `incoming` or `outgoing`; `limit` is 1–200 with a default of 20. Keep other conditions unchanged when continuing with `cursor=page.next_cursor`.

The Python API accepts integer Unix timestamps for `sent_after` and `sent_before`, excluding boundaries; the LLM-facing tools instead accept datetime strings. `read_messages()` requires an internal archive `message_id`, not a platform ID. `before` and `after` each accept 0–50, defaulting to 10 and excluding the anchor. Omitting the ID starts from the latest message; an unknown specified ID raises `ValueError`.

`read_messages()` returns a dictionary containing chronological archive snapshots in `messages`, plus `anchor_id`, `has_more_before`, and `has_more_after`, rather than a `MessageHistoryPage`. These service APIs do not apply the session tools' cross-session authorization on a plugin's behalf; plugins must check access themselves.

## Data Storage

Store persistent data in the plugin's dedicated data directory to avoid conflicts with other plugins:

```python
import json
from pathlib import Path

class MyPlugin(BasePlugin):
    def __init__(self, ctx, cfg):
        super().__init__(ctx, cfg)
        self.data_dir: Path = None
        self.data_file: Path = None

    async def initialize(self):
        self.data_dir = self.ctx.get_plugin_data_dir()
        # Path: data/plugin_data/my_plugin/

        self.data_file = self.data_dir / "data.json"
        if not self.data_file.exists():
            self.data_file.write_text("{}", encoding="utf-8")

    def load_data(self) -> dict:
        return json.loads(self.data_file.read_text(encoding="utf-8"))

    def save_data(self, data: dict):
        self.data_file.write_text(
            json.dumps(data, ensure_ascii=False, indent=2),
            encoding="utf-8"
        )
```

## Register Plugin-Owned Providers and Adapters

A plugin can expose its own Provider and Adapter types without placing files in KiraAI core directories. Register a component from the plugin lifecycle through `self.ctx`; do not hard-code an absolute path or derive another plugin's ID.

```text
data/plugins/my_plugin/
├── main.py
├── provider/
│   ├── manifest.json
│   ├── provider.py       # Or __init__.py; defines a BaseProvider subclass
│   ├── schema.json       # Optional
│   └── icon.svg          # Optional manifest icon
└── adapter/
    ├── manifest.json
    ├── adapter.py        # Or __init__.py; defines a BaseAdapter subclass
    ├── schema.json       # Optional
    └── icon.svg          # Optional manifest icon
```

The path passed to the API is relative to the calling plugin root. The plugin ID is resolved by KiraAI from the calling module, and the registration is recorded as a component owned by that plugin.

```python
class MyPlugin(BasePlugin):
    async def initialize(self):
        await self.ctx.register_provider("provider")
        await self.ctx.register_adapter("adapter")
```

Each component directory must contain a `manifest.json` with a non-empty `name`. The name becomes the Provider format or Adapter platform and must not collide with another registered type. `provider.py` must define a `BaseProvider` subclass; `adapter.py` must define a `BaseAdapter` subclass. Only classes defined by that component module are selected.

Provider and Adapter manifests use the same optional `icon` and `icon-dark` fields as built-in components. Paths are relative to the component's `manifest.json`, must remain inside that component directory, and are displayed by the WebUI when the type is available.

### Lifecycle and Explicit Unregistration

KiraAI records registered types in the owning plugin's component registry. When the plugin is disabled or terminated, KiraAI stops runtime Adapter instances, unregisters Adapter types, and then unregisters Provider types automatically. Stored Provider and Adapter configuration is kept, but a type cannot be enabled or instantiated until its plugin is enabled again.

A plugin normally does **not** call these methods from `terminate()`. Use explicit unregistration only when the plugin wants to withdraw a component while it is still running:

```python
await self.ctx.unregister_adapter("my_adapter_platform")
await self.ctx.unregister_provider("my_provider_format")
```

Both registration and unregistration are asynchronous and raise an error for invalid paths, invalid component classes, unavailable managers, or conflicting type names. Let initialization failures surface in the plugin logs instead of silently ignoring them.
## Background Tasks

For polling or long-running tasks, use `asyncio.create_task()` and cancel in `terminate()`:

```python
import asyncio

class MyPlugin(BasePlugin):
    def __init__(self, ctx, cfg):
        super().__init__(ctx, cfg)
        self._task: asyncio.Task = None

    async def initialize(self):
        self._task = asyncio.create_task(self._background_loop())

    async def terminate(self):
        if self._task:
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass

    async def _background_loop(self):
        while True:
            try:
                await self._do_work()
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Background task error: {e}")
            await asyncio.sleep(60)  # Run every 60 seconds
```

## Proactive Message Push

Plugins can proactively send messages to a session without waiting for a user trigger, via `ctx.publish_notice()`:

```python
from core.chat import MessageChain
from core.chat.message_elements import Text

class MyPlugin(BasePlugin):
    async def send_notice(self, session_id: str, content: str):
        """
        session_id format: {adapter_name}:{type}:{id}
          - Direct message: "napcat:dm:123456"
          - Group message:  "napcat:gm:654321"
        """
        chain = MessageChain([Text(content)])
        await self.ctx.publish_notice(
            session=session_id,
            chain=chain,
            is_mentioned=True
        )
```