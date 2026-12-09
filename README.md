# ThingWeave for Cursor / Grok Build

A ThingWeave client integration for hardware feasibility and project planning. It includes three skills for feasibility research, design-stage guidance, and project handoff.

## Quick install (one-click MCP)

- **Add ThingWeave (full workspace, Google OAuth 2.1)**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=thingweave&config=eyJ1cmwiOiJodHRwczovL3RoaW5nd2VhdmUuY29tL21jcCJ9)
- **Add Public Guides Only (read-only, no sign-in)**: [Add Public Guides to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=thingweave-public&config=eyJ1cmwiOiJodHRwczovL3RoaW5nd2VhdmUuY29tL21jcC9wdWJsaWMifQ%3D%3D)

Or copy into `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "thingweave": {
      "url": "https://thingweave.com/mcp"
    }
  }
}
```

## Local plugin installation (fallback)

For a local editor installation on macOS or Linux, extract the ZIP so the manifest is at `~/.cursor/plugins/local/thingweave/.cursor-plugin/plugin.json`, then restart the editor and open plugin settings. For a marketplace submission, put the extracted files at the root of a public plugin repository and submit its URL at https://cursor.com/marketplace/publish.

## Connect your workspace

Connect the `thingweave` MCP server. Follow the browser sign-in and review the scopes before authorizing. To check the connection without changing a project, ask “Which ThingWeave projects can this client access?” An empty list is normal for a new account. If you have a project, bind it from your account before requesting private project information. The workflow uses your client's model and the project information you authorize.

连接 `thingweave` 服务后，按浏览器提示登录并选择授权范围。测试时可先询问「这个客户端能访问哪些 ThingWeave 项目？」。新账户可能返回空列表。你可以在工作区管理项目绑定，在授权页面撤销连接。

Workspace: https://thingweave.com/account
Help: https://thingweave.com/docs
Revoke client access: https://thingweave.com/oauth/grants
Support: privacy@thingweave.com
Privacy: https://thingweave.com/privacy
Terms: https://thingweave.com/terms
