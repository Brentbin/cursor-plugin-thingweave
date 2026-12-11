# ThingWeave for Cursor / Grok Build

A ThingWeave (`0.4.0`) client integration for hardware feasibility and project planning. It includes three skills for feasibility research, design-stage guidance, and project handoff (including Topology 1 external compute).

For a local editor installation on macOS or Linux, extract the ZIP so the manifest is at `~/.cursor/plugins/local/thingweave/.cursor-plugin/plugin.json`, then restart the editor and open plugin settings. For a marketplace submission, put the extracted files at the root of a public plugin repository and submit its URL at https://cursor.com/marketplace/publish.

## Connect your workspace

Connect the `thingweave` MCP server (`https://thingweave.com/mcp`). Follow the browser sign-in (`openid email profile` only) and review the OAuth 2.1 scopes before authorizing:

- `read` *(required)* — read connected projects, requirements, research, build plans, compute tasks (`compute_tasks_list`, `compute_task_get`), and approved attachments.
- `project:write` *(optional)* — create/bind projects (`project_create`, `project_bind`), submit requirements, checkpoints, research, build plans, decisions, and cases.
- `attachment:write` *(optional)* — prepare and upload UTF-8 `.txt` attachments (`<= 5 MiB`, each requiring per-file SHA-256 web approval).
- `export` *(optional)* — export owner-only UTF-8 project packages (`asset_export`).
- `compute:write` *(optional)* — submit and update Topology 1 external compute/simulation/calibration tasks (`compute_task_submit`, `compute_task_update`) and structured experiment results (`experiment_result_submit`). ThingWeave never collects, stores, or proxies Google Colab OAuth tokens.
- `offline_access` *(when requested)* — 5-minute access tokens, 30-day idle sliding refresh expiry, 90-day absolute maximum lifetime.

To check the connection without changing a project, ask “Which ThingWeave projects can this client access?” An empty list is normal for a new account. If you have a project, bind it from your account before requesting private project information. The workflow uses your client's model and the project information you authorize. For guide and board lookups without signing in, `https://thingweave.com/mcp/public` serves `search_guides`, `get_guide`, `certification_path`, `hardware_stage_checklist`, `search_dev_boards`, `get_dev_board_spec`.

## Explicit boundaries

Formal quoting, parts procurement, manufacturing, payment, and engineering sign-off are explicitly out of scope (`payment.can_charge` is `false`). ThingWeave never collects, stores, or proxies Google Colab OAuth tokens.

连接 `thingweave` 服务后，按浏览器提示登录并选择授权范围（含 `compute:write` 与拓扑一计算工具）。正式报价、物料采购、制造履约、支付与工程签核明确不在服务范围内。

Workspace: https://thingweave.com/account
Help: https://thingweave.com/docs
Revoke client access: https://thingweave.com/oauth/grants
Support: privacy@thingweave.com
Privacy: https://thingweave.com/privacy
Terms: https://thingweave.com/terms
