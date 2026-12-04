# Mandatory SYMBIOTYC RemoteView Wiki-first instructions

For any work involving RemoteView, OAuth, MCP, remote devices, pairing, heartbeat, remote execution or diagnostics, the agent MUST first read the normative Wiki policy:
https://github.com/SYMBIOTYC/SYMBIOTYC-CLOUD-WIKI/blob/main/docs/remoteview-agent-wiki-first-policy-2026-12-04.md

Then read the root Wiki README and all canonical documents linked by that policy, including the mandatory integration standard, RemoteView architecture/protocol runbook, ecosystem connection inventory and current OAuth staging record. The Wiki is the source of truth for contracts, security boundaries and acceptance criteria. Inspect live repository/provider state separately and record the Wiki and implementation revisions used.

Follow the six ordered acceptance gates without skipping:
1. OAuth discovery and protected HTTP ingress.
2. JWT regression matrix: missing, malformed, expired, not-yet-valid, wrong issuer/audience, unknown key, invalid signature, and valid signed token.
3. Authenticated MCP initialize and tools/list.
4. Verify all five tools: remote_pair, remote_status, remote_execute, remote_job_result and remote_job_cancel.
5. Authorized iMac pairing; verify device identity and at least two consecutive heartbeat samples each strictly younger than 20 seconds.
6. Read-only system_info and controlled diagnostics, with audit correlation and sensitive-data redaction.

Update the relevant Wiki documentation in the same PR/change whenever a RemoteView contract, implementation, security control, deployment, tool schema, runbook or acceptance criterion changes. A PR merge, green CI, Worker deployment or configuration read-back is not runtime acceptance evidence. Mark unavailable tests BLOCKED, not PASS; never invent results or bypass authorization, RBAC, tenant scoping or audit controls. Never commit tokens, assertions, client secrets, pairing codes or device credentials.

These instructions apply to agents operating in this repository and do not grant access or authorization. Host platform system/developer instructions and explicit user/device authorization remain controlling.
