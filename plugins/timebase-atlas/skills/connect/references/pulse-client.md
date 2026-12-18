# The Pulse client for Claude Code

## The shared `Claude` client (Atlas and Pulse 2.0.2 or later)

A Pulse administrator registers this client **once per site**, in the Pulse web interface under
**Clients**. Every user of the plugin signs in through it with their own Pulse account.

| Field | Value | Why |
|---|---|---|
| Client id | `Claude` | The plugin's bundled connection names this id and cannot be configured with another |
| User access only | On | Users sign in through the client without its secret, and machine-to-machine access is switched off for it. Without this the sign-in fails, because the plugin holds no secret |
| Grant Types | `authorization_code`, `refresh_token` | The browser sign-in, plus silent renewal. `client_credentials` is refused for a User access only client whether listed or not |
| Scopes | `openid`, `profile`, `offline_access` | Pulse issues a refresh token only when the client has `offline_access`. Without it the session ends after one hour |
| Redirect URIs | `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback` | Pulse matches the whole string exactly, and Claude Code versions differ in which host they send. Port `8765` is fixed in the plugin. No trailing slash |
| Audiences | `Atlas` | Pulse builds the token audience from the client, and Atlas rejects a token without its own id. `Atlas` is the default value of Atlas's `Pulse:Auth:ClientId`; use that site's value if it was changed. A User access only client cannot carry the `Pulse` or `PulseAdmin` audience: the save is refused |
| Token Expiry, Refresh Token Expiry | leave the defaults | One hour, renewed silently. A refresh token not used for seven days expires, and the user signs in again |

What the setting means for the site:

- **No secret leaves Pulse.** The client still has one, but it is not used and the client page
  hides it.
- **Anyone with a Pulse account can sign in through it**, and gets exactly the access their own
  account has. There is no consent screen.
- **To stop every session at once**, disable the client. Sign-in and renewal through it are
  refused until it is enabled again. This is a pause: a session that has not expired carries on
  when the client is enabled again.
- **To end those sessions for good**, delete the client. Pulse removes the sign-ins issued
  through it, so each user has to sign in again. There is no secret to rotate, so this is the
  way to revoke access.

Nothing changes on a user's account. The role the user already holds is what the token carries.

## A client of your own (older sites, or a different port)

Where the shared client is not available, a Pulse administrator registers one client per person,
so a secret can be revoked without affecting anyone else. Suggested name:
`claude-code-<person>`. Same grant types, scopes and audience as above, one redirect URI
`http://localhost:<port>/callback`, and **User access only off**. Copy the generated secret when
the client is saved.

After `claude mcp add`, the entry in the user's Claude Code configuration looks like this. The
client secret is not in it; it lives in the credential store.

```json
"Timebase-Atlas": {
  "type": "http",
  "url": "https://<atlas-host>:4552/mcp",
  "oauth": {
    "clientId": "<client id>",
    "callbackPort": 8765
  }
}
```

The client secret can only be supplied when the server is added. To change it, remove the entry
(`claude mcp remove Timebase-Atlas`) and add it again.

## How discovery works

Claude Code finds Pulse on its own. An unauthenticated call to `/mcp` answers `401` with a
`WWW-Authenticate` header that points at
`https://<atlas-host>:4552/.well-known/oauth-protected-resource`, and that document names Pulse
as the authorization server. Pulse does not support dynamic client registration, which is why
the client id and a fixed callback port are set up front.

## Read-only alternative: a component token

For a script or a short read-only session, a client can instead send a static
`Authorization: Bearer <token>` header carrying a Pulse token obtained with a client id and
secret (`client_credentials`) whose audience includes `Atlas`. That gives the read tools only,
the token expires after an hour by default, and the header does not renew itself. It needs a
client that is **not** User access only. Prefer the sign-in for day-to-day work and for any write
access. Never place a token in a file under version control.
