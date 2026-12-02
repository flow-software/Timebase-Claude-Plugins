# Historian connection troubleshooting

| Symptom | Cause | What to do |
|---|---|---|
| Signed in, but every call answers `401` | The token's audience does not include the Historian. Pulse builds it from the client's Audiences | A Pulse administrator adds `Historian` to the `Claude` client's Audiences. Then sign out and in again, because a token already issued keeps its old audience |
| The connection stays at "needs authentication" and no browser opens, or Claude Code reports it cannot find where to sign in | The Historian is older than 2.0.2 and publishes no sign-in discovery | Upgrade the Historian and Pulse to 2.0.2 or later |
| The browser shows a Pulse error, or the token request is refused | The site has no client named `Claude`, it is not set to User access only, it is disabled, or Pulse is older than 2.0.2 | A Pulse administrator creates or fixes the `Claude` client with the values in the connect skill |
| Pulse shows an invalid redirect URI error in the browser | The registered redirect URI differs from what Claude Code sent | Register both `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback` on the `Claude` client, exactly, with no trailing slash |
| Sign-in fails saying the callback port is already in use | Another program listens on `8765`, or another sign-in is in progress | Find it (`netstat -ano` on Windows, `lsof -i :8765` elsewhere) and stop it. Finish one plugin's sign-in before starting another's |
| Asked to sign in again after about a week away | A refresh token not used within seven days expires | Sign in again. This is expected |
| Works for about an hour, then every call fails until the user signs in again | The `Claude` client lacks `offline_access` in its Scopes or `refresh_token` in its Grant Types | Add both to the client in Pulse and sign in again |
| Certificate or TLS error | The Historian or Pulse certificate is issued by Pulse's private root CA, which this machine does not trust, or the certificate does not cover the name used | Install the Pulse root CA (from Pulse's Certificates page) in the workstation's trusted root store. Check the address matches a name on the certificate |
| The browser sign-in page does not load | Pulse's public address does not resolve from this machine | The sign-in goes to Pulse's public address, not to the Historian. That name must resolve from the workstation. A site configuration fix for the Pulse administrator |
| Signed in, but there is no tool to create a dataset, add a tag or write a value | The account does not hold the Administrator role in Pulse. The Historian hides the write tools from it | The role comes from the user, not the client. Sign in with an administrator account or ask the Pulse administrator for the role |
| `GetLogs` answers that it requires the `pulse:administrator` role | It answers administrators only | Sign in with an administrator account if you need the logs |
| A parsing failure, or "response was not valid MCP" | The address is slightly wrong | It must end in `/mcp`, with no trailing slash and no extra path |
| Nothing reaches the endpoint | Port `4512` is blocked or not published from the container | Confirm the port is reachable from this machine |
| A tool answer begins `ERROR:` | The call reached the Historian and was refused, for example a dataset or tag name that does not exist. Names are case-sensitive | Read the rest of the message; it says which tool lists the valid names |
| A tool answer begins `[tool '...' failed]` with a JSON conversion message | A time was not an ISO 8601 date-time, for example "yesterday" | Convert the time to ISO 8601 UTC, such as `2026-05-21T10:00:00Z`, and call again |

## What the Historian's MCP server does not do

- It deletes nothing: there is no tool to remove a dataset, a tag or a value.
- It gives no write access to a component token, or to a user without the administrator role.
- It does no averaging, resampling or other calculation. It returns stored points.
- It reaches no files and runs no commands on the Historian host.
