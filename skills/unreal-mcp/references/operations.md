# Operations: Console Commands, Settings, Recovery

Read this when something is misbehaving with the MCP server (tools missing, port collision, stale tool registry), or when you need a non-default configuration.

## Console commands

Run these from the Unreal Editor console (`~`).

| Command                                              | Use it for                                                                                               |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| `ModelContextProtocol.StartServer [port]`            | Start the MCP server. Pass a port to override the default (e.g. when 8000 is in use).                    |
| `ModelContextProtocol.StopServer`                    | Stop the server. Useful if the registry is in a bad state and you want a clean restart.                  |
| `ModelContextProtocol.RefreshTools`                  | Re-register every toolset. Run this after the user enables a new toolset plugin.                         |
| `ModelContextProtocol.GenerateClientConfig <client>` | Regenerate the per-client config file. Args: `ClaudeCode`, `Cursor`, `VSCode`, `Gemini`, `Codex`, `All`. |

## Tool-search mode

`tools/list` has two modes, controlled by the `bEnableToolSearch` UPROPERTY on `UModelContextProtocolSettings` (default `true`):

- **`True`** (default): `tools/list` returns only the tool-search meta-tools: `list_toolsets`, `describe_toolsets`, `describe_tools`, `call_tool` from 5.9, or `list_toolsets`, `describe_toolset`, `call_tool` in 5.8. Toolset tools are dispatched server-side through `call_tool` and stay out of the prompt; the catalog never changes mid-session, so the prompt cache stays warm.
- **`False`**: every toolset tool is registered as a native MCP tool at startup, schemas visible upfront. Used by the hash-mapping commandlet.

Override in the same `.ini` used for `bAutoStartServer`:

```ini
[/Script/ModelContextProtocolEngine.ModelContextProtocolSettings]
bEnableToolSearch=False
```

## Proxy recovery

With the optional proxy, the client connects to `unreal-mcp-proxy` instead of directly to `unreal-mcp`. The proxy keeps that client session open while it reconnects to Unreal. Do not replace it with a second direct connection during normal recovery.

- `unreal_mcp_status` reports whether the proxy holds an initialized upstream session. It does not test current reachability.
- Visible tools can come from a stored catalog. Verify live access with a read-only Unreal tool call.
- With no stored catalog and no upstream session, the proxy exposes only `unreal_mcp_status`. After recovery, it sends `notifications/tools/list_changed`.
- Clients must fetch `tools/list` again after that notification. A client that ignores it can keep the status-only catalog, or an older cached catalog. Once Unreal is reachable, use the client's reconnect or configuration-reload action if available. Otherwise, restart the client to obtain the catalog. This is a client refresh limitation, not the normal proxy recovery workflow.
- Killing the proxy closes the client's STDIO connection. `Transport closed` then needs client reconnection; starting an unrelated proxy process cannot repair that connection. Ask before stopping active proxies.

If calls still fail, check the editor's MCP startup log, the configured endpoint, and proxy stderr. With multiple editors, identify which process owns the configured port. A running editor alone does not prove that the proxy targets its MCP server. Follow the recorded `.mcp.json` entry and the engine's `Extras/Proxy/README.md` for your build's transport limits.

## Identify the editor

With several editors running, confirm which one answers before making changes.

- Recent engine builds include instance metadata in the `initialize` result, and in `server/discover` on protocol `2026-07-28`, under `_meta["com.epicgames.unrealengine/instance"]`: `processId`, `engineVersion`, `engineBranch`, `engineChangelist`, `projectName`, `engineDirectory`, `projectDirectory`, `projectFile`. Probe the configured endpoint and compare `projectDirectory` or `engineDirectory` with the workspace you expect.
- That checks the port, not your session: a client that loaded an older configuration can still reach a different editor. If `execute_python` is available, run `import os; print(os.getpid())` once and compare it with `processId`.
- Without the metadata, find the process that owns the configured port and check its executable path.

## Troubleshooting matrix

| Symptom                                               | What to do                                                                                                                                                                                                                                                                                                          |
|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unreal tools are missing, or `list_toolsets` errors | Check for both `unreal-mcp` and `unreal-mcp-proxy` in the client configuration. Check the editor's MCP startup log and configured endpoint. For a proxy connection, follow **Proxy recovery** above before concluding that the editor is stopped. |
| Editor logs "Failed to listen on port"                | Another process holds the default port. Change `ServerPortNumber` in the per-user `EditorPerProjectUserSettings.ini` (see `setup.md`), or pass `-ModelContextProtocolPort=<port>` on the next launch; restart the editor, and re-run `ModelContextProtocol.GenerateClientConfig ClaudeCode` to refresh `.mcp.json`. With several editors, give each workspace its own port (`setup.md` step 5). |
| A toolset you expect (e.g. a Niagara one) is missing   | Run `ModelContextProtocol.RefreshTools`. If still missing, the toolset's plugin may not be enabled in the `.uproject`. Check there.                                                                                                                                                                                 |
| Tool calls hang or return errors                      | Editor may be busy compiling, loading a level, or in PIE. Wait and retry. For long compiles on Windows, prefer `LiveCodingToolset.CompileLiveCoding`. It returns when the compile actually finishes. On macOS and Linux the toolset is not registered: see **Known toolset quirks**.                                                                                                                           |
| `AIAssistantToolset.GetDockedContext` returns empty   | The Claude Code tab must be docked inside an asset editor (Blueprint, Material, etc.) to provide docked context. If undocked, that tool has nothing to report.                                                                                                                                                      |
| Concurrent tool calls produce conflicting results     | MCP accepts concurrent requests and handles dispatch synchronization. Serialize dependent calls and mutations that affect the same state. Use parallel calls only for independent work when the tools support safe overlap.                                                                                         |

## Known toolset quirks

Engine-side behaviours that look like tool failures but are not. Check the names against what `describe_toolsets` returns for your engine; remove an entry once the engine fixes it.

- **Optional struct parameters can't always be omitted (reported for 5.8.3; in 5.9 such parameters declare `"default": null` in the schema).** A parameter documented as optional, and absent from the schema's `required` list, can still fail when left out of `arguments`. The error reads `input param "<name>" needs a default value`. Pass an explicit `null` for each such parameter; this gives the documented default behaviour. For example, in 5.8 `EditorToolset.EditorAppToolset.CaptureViewport` takes `{"captureTransform": null, "annotations": null}`.
- **`SceneTools.take_screenshot` does not exist (5.8 and 5.9).** The `SlateInspectorToolset` `Screenshot` description tells you to use it for the 3D viewport. Keep `Screenshot` for Editor UI. For the 3D viewport use `SceneCaptureToolset` from 5.9 (`CaptureEditorViewport` for an editor viewport, `CaptureGameViewport` for PIE with its UI, `Capture` for an offscreen render), or `EditorToolset.EditorAppToolset.CaptureViewport` in 5.8.
- **Toolset names can repeat a segment.** Many toolsets are registered as `Module.Class`, e.g. `LiveCodingToolset.LiveCodingToolset` or `SlateInspectorToolset.SlateInspectorToolset`, so the full tool name is `LiveCodingToolset.LiveCodingToolset.CompileLiveCoding`. Short names in this skill refer to the tool; take the exact `toolset_name` from `list_toolsets`.
- **`LiveCodingToolset` is Windows-only.** UnrealBuildTool enables Live Coding only for Win64 x64 targets (`bWithLiveCoding`). On macOS and Linux the toolset is reported as not registered, so its absence does not mean the editor is broken. Close the editor, build the editor target (`Engine/Build/BatchFiles/Mac/Build.sh <Project>Editor Mac Development -Project=<abs path>.uproject -WaitMutex`, or the Linux equivalent), then relaunch with `-ModelContextProtocolStartServer`.
