# NodeMender for Linux VPS monitoring
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aibitious-labs-nodemender-mcp-bedca63c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aibitious-labs-nodemender-mcp-bedca63c)


[NodeMender](https://nodemender.com/) connects servers you manage to ChatGPT and compatible MCP clients. Check which enrolled hosts are online, inspect systemd services and read permitted logs. Review signed operation receipts to see what happened on a host.

This repository contains setup guidance and client configuration for the hosted service. The server and host agent are distributed separately.

## Check a server from ChatGPT

1. Open the [NodeMender dashboard](https://mcp.nodemender.com/dashboard?signup=1) and sign in or create an account.
2. In **Hosts**, enroll a Linux VPS you administer. Follow the installer instructions for that host. Keep enrollment credentials out of chats, issues and source control.
3. Wait until the agent comes online. Start with a policy that allows only the reads you need.
4. Connect the [NodeMender plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac4c3b6d3948191a9e0683e37705c2f). Choose the workspace where you enrolled the VPS.
5. Ask a read-only question.

> Which of my enrolled Linux servers are online? Only list hosts and their connection status.

An online host means its agent is connected. If a deployment failed, check the service separately. Replace the example names below with an enrolled host and an allowed unit.

> On demo-vps, check the status of example.service. If it has failed, summarize the last ten permitted log lines. Do not change files or restart anything.

If the host is missing, check the connected workspace and your role. If logs are unavailable, review the host policy and operating system permissions. Avoid granting broad access for a single diagnostic check.

## Connect a remote MCP client

Use a client that supports Streamable HTTP and OAuth. Add `https://mcp.nodemender.com/mcp` as a remote MCP server and complete authorization in the browser. The agent connects outbound from the enrolled host. A client configuration alone does not enroll a server.

For clients that accept an `mcpServers` object, merge the relevant entry from [the example configuration](mcp.example.json) into your existing settings. Configuration formats differ by client. Never commit tokens.

| Setting | Value |
| --- | --- |
| Registry identifier | [io.github.Aibitious-Labs/nodemender](https://registry.modelcontextprotocol.io/v0.1/servers?search=nodemender) |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Category | DevOps, monitoring and infrastructure |

## Permissions and changes

Workspace roles and per-host policies limit access. A service restart requires a policy permitting that action. Where approval is enabled, an owner or admin approves the specific request before execution. Maintain separate recovery access and backups.

## Resources

- [Documentation](https://nodemender.com/docs/nodemender)
- [Troubleshoot a Linux VPS after a deployment](https://nodemender.com/guides/diagnose-vps-from-chat)
- [Pricing and plan limits](https://nodemender.com/pricing)
- [Security](https://nodemender.com/security) · [Privacy](https://nodemender.com/privacy) · [Support](https://nodemender.com/support)

The Apache-2.0 license in this repository covers the included documentation and examples. Access to the hosted service is subject to the [NodeMender terms](https://nodemender.com/terms).
