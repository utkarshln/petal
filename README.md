# Petal

A fast, simple API client for the Mac that AI agents can use too.

**[Website](https://usepetal.pages.dev)** · **[Download 2.2.0](https://github.com/utkarshln/petal/releases/latest)** (Apple Silicon, M1 or newer)

![Petal showing a request and its reply](petal.jpg)

## With AI agents

An agent such as Claude Code or Codex uses Petal in place of cURL:

```sh
/Applications/Petal.app/Contents/Resources/petal curl http://localhost:8080/orders
```

- GET, HEAD and OPTIONS go straight out, once you have allowed agents.
- Everything else opens filled in and waits for you to approve or decline.
- A read also waits if it has a body or uses a saved value such as a token.

To set it up, open Settings, Agents in Petal, choose **Copy instructions**, and paste them into your `CLAUDE.md` or `AGENTS.md`. This is an agreement with the agent, not a lock: an agent that may run any command can still run cURL.

## Also

- Imports Postman, OpenAPI, Swagger and cURL
- HTTP/2, GraphQL, WebSocket, live event streams, OAuth 2.0
- Copies requests as Spring RestClient and WebClient, Java, OkHttp, fetch, Axios, Python or cURL
- No account, cloud or telemetry. Saved work is encrypted on your Mac

## Install

1. Open the installer and drag Petal to Applications.
2. Petal is not signed with an Apple Developer ID or notarized yet, so macOS will say it cannot verify the developer. If you are happy to go on, open System Settings, Privacy & Security, and choose **Open Anyway**.

Check the download with `shasum -a 256 ~/Downloads/Petal-2.2.0-arm64.dmg`. It should print:

```
3390b9dd8247c6f4d93eecf43c6c6a036c4c6bc854d415f15897840855007d37
```

On a work Mac, ask your IT team first. Petal has had no independent penetration test and does not update itself. See the [security notes](SECURITY.md) for how it protects your data and what it does not cover.

This repository holds the installer and notes. The source code is not public.
