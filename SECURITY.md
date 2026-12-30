# Security and privacy

Petal contacts only the servers you send requests to, the OAuth servers you enter, and the proxy you or macOS set. It has no telemetry, update check or crash upload.

## Threats

| Threat | Defence | Evidence |
| --- | --- | --- |
| Someone copies Petal's folder | AES-256-GCM files, key wrapped by the keychain, never a readable fallback | `vault.test.js`; app check "nothing secret is readable on disk" |
| An imported script misbehaves | Asks before the first run. No network, files, storage or app access. 8 s limit and output caps | app checks "scripts cannot reach the network", "imported scripts wait for a yes" |
| Unreviewed scripts slip into a trusted place | The mark follows a request when it is moved, saved, duplicated, reopened, or its collection is deleted | "unreviewed scripts stay unreviewed" |
| A reply contains hostile HTML | Shown in an iframe with every sandbox restriction. The page policy allows no connections | "HTML preview" app check |
| The window is compromised | Sandbox, context isolation, no Node, a fixed list of calls, each checked. Only files you picked can be read | `vault.test.js` "rejects malformed or unexpected messages" |
| Another program attaches a debugger | Inspect and `NODE_OPTIONS` fuses off, and debugging ports refused before unlocking | `test/release.mjs` |
| An agent sends something you did not want | Only plain reading requests skip the question. The rest wait for a yes, which cannot be given in the first 0.8 s or after the agent has gone. No cookies or client certificates are lent, and saved values only after approval | `agent.test.js`, "agents" in `features.mjs` |
| A website or another computer uses the agent channel | It is a socket file that only your macOS user can open, not a network port | `agent.test.js` |
| A share link carries something harmful | A link only fills in the Import window. Nothing is added until you agree, scripts still ask, and size is limited | `edge.test.js`, "sharing" in `features.mjs` |
| Secrets leak through sharing | Exports blank secrets unless you ask, also inside JSON bodies. Links always do. History masks them. Code uses environment variables | `import.test.js`, "history masks secrets" |
| Redirects leak credentials | When the host changes, `Authorization`, `Cookie`, the key set under Auth and every header named like a secret are dropped | `net.test.js`, `edge.test.js` |
| Production changed by mistake | Marked window and a question before any method but GET, HEAD, OPTIONS. Enter lands on Cancel. A script that turns a read into a change is stopped | "changing production asks first", `edge.test.js` |
| A path value or a look-alike host sends a request elsewhere | `.` and `..` refused. Only complete local addresses count as local | `edge.test.js` |
| A hostile reply or import freezes the app | Limits on nesting, on repeated variables and on generated examples | `edge.test.js`, "edges" in `features.mjs` |

**Not defended:** malware already running as you with keychain access, or someone at your unlocked Mac.

## Found and fixed during this review

1. **Unreviewed scripts could become trusted.** Dragging a request from an unreviewed import into your own collection, or deleting the import while its tab was open, let its scripts run without a question.
2. **Debugging ports were open.** Any local program could start Petal with a debugging switch and read unlocked data. This was also true of 1.1.0.

## Electron's security checklist

| Item | State |
| --- | --- |
| Load only secure content; own protocol instead of `file://` | Yes, `app://petal` |
| No Node in the window, context isolation, sandbox, `webSecurity` | Yes |
| Permission requests refused | Yes, all |
| Content Security Policy | Yes. `style-src` allows inline styles, which the editor needs |
| Navigation, new windows and webviews blocked | Yes |
| `shell.openExternal` only with checked addresses | Yes, http and https only. Links ask first |
| Sender of each message checked | Yes |
| Fuses | Run-as-Node, `NODE_OPTIONS`, inspect and extra `file://` rights off. Only the packed app loads, and its integrity is checked |
| Current Electron | 45.8.2 |

## Dependencies

`npm audit` on 29 December 2026 reports problems in `tar`, `minimatch` and `semver`. All come from `electron-builder`, the packaging tool, and none is in the app. The suggested fix downgrades electron-builder by a major version, so it was not applied. The packaged app contains only the bundled files in `dist/`, not `node_modules`.

## Limits

- The app is signed ad hoc and not notarized. *Requires external credentials:* an Apple Developer account.
- Without that signature, macOS hardened runtime is off, and the build allows unsigned libraries and executable memory. Tighten these when signing.
- Anyone who can replace the app file could install a changed copy, because nothing proves who built it.
- No outside penetration test, and no audit log or central control for a company.
- Any program running as you can use the agent channel to send reading requests, as it could with cURL. Turn it off in Settings, **Agents**. A GET can still change data on a badly made server, and approving an agent's request gives the agent the reply.
- Files you export and share links are not encrypted. Secrets in scripts, notes, and text or XML bodies are not found.
- Variable values and tokens are in the window's memory while Petal is open.
