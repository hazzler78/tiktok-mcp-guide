# Posting to TikTok from an MCP server: a practical guide

How to give an AI agent (or any MCP client) the ability to post videos to a
TikTok account with plain tool calls — no browser window, no terminal, and no
OAuth tokens stored in a browser.

This guide generalises a working implementation. The reference code lives in
this repository (`api/mcp.js` and `api/_tiktok-core.js`); the shorter
implementation notes are in `docs/tiktok-mcp.md`. Everything here is written
so you can rebuild the same thing for your own TikTok account, your own app,
and your own hosting.

## The problem this solves

A common first version of "post to TikTok from a web app" runs entirely in
the browser: Login Kit for OAuth, the Content Posting API for publishing,
and the resulting tokens kept in the browser's `localStorage`. That works,
but it has three practical problems:

1. The connection silently disappears when the browser storage is cleared
   or the token is lost — the account is suddenly "not connected".
2. Every post requires the account owner's own browser, signed in to the
   right account.
3. An agent cannot post with a normal tool call; it has to drive a whole
   browser flow every time.

Moving the tokens server-side and exposing an MCP endpoint fixes all three:
the agent posts with one tool call, from anywhere, and the connection
survives until the refresh token expires (about a year) or the owner revokes
the app.

## Architecture

- **Endpoint:** `POST /api/mcp` on your app (for example
  `https://your-app.vercel.app/api/mcp`).
- **Transport:** MCP over Streamable HTTP, JSON-RPC 2.0.
- **Auth:** a bearer key — `Authorization: Bearer <YOUR_MCP_API_KEY>`.
  Compare it in constant time to avoid timing attacks. The key exists only
  as an environment variable on the host (and in the MCP client's own
  secure configuration).
- **Function timeout:** give the endpoint a generous budget (the reference
  implementation uses `maxDuration: 300` seconds on Vercel), because the
  server downloads and re-uploads the video itself.
- **Tools:**

  | Tool | What it does |
  |---|---|
  | `creator_info` | Shows the connected account (open_id, username, display name, avatar, via TikTok's `user/info`) plus the privacy levels TikTok offers for that account (via the creator info endpoint). Use it to verify a connection. |
  | `post_video` | Posts a video. The server downloads the file from a URL you pass and uploads it to TikTok itself with `FILE_UPLOAD` (see "Chunk math" below). A `PULL_FROM_URL` mode exists, but it requires the video's domain to be verified for your app in the TikTok developer portal, so `FILE_UPLOAD` is the main path. Returns a `publish_id`. |
  | `upload_draft` | Uploads a video as a draft to the creator's TikTok inbox instead of posting it (see "The second door: upload to inbox (drafts)" below). The creator finishes the post in the TikTok app. Returns a `publish_id`. |
  | `post_status` | Checks the status (and failure reason, if any) of a `publish_id`. |

## How the tokens are stored

1. The one-time connect flow (below) produces a **token bundle**: access
   token, refresh token, open_id, and expiry timestamps.
2. The bundle is encrypted with **AES-256-GCM**. The encryption key is
   32 bytes, supplied as 64 hex characters in an environment variable
   (generate it with `openssl rand -hex 32`).
3. The ciphertext is stored as a **private object in Vercel Blob**
   (the reference implementation uses the path
   `tiktok-mcp/token-bundle.json`). Access goes through
   `BLOB_READ_WRITE_TOKEN`, which Vercel injects automatically when you
   connect a Blob store to the project. The free tier is plenty — the
   bundle is a few hundred bytes.
4. When the access token nears expiry, the server refreshes it with the
   refresh token and **stores the rotated bundle**. TikTok rotates the
   refresh token on refresh, so the new one must always be written back,
   or the connection dies.
5. If the refresh token expires or the owner revokes the app, the tools
   answer `connection_expired` / `not_connected` and the owner connects
   once more.

Treat the encryption key like a client secret. It cannot be recovered from
the ciphertext; losing it is not fatal (you just reconnect once), but do
not commit it anywhere.

## Prerequisites

- A TikTok developer app that is **approved and Live in production** in the
  TikTok developer portal, with the scopes `user.info.basic`,
  `video.publish`, and `video.upload`.
- A hosted web app with serverless functions (the reference uses Vercel).
- A Blob store (or any private object storage your functions can read and
  write) for the encrypted token bundle.

Note that an approved app is not the same as an approved **Content Posting
API audit**. The audit is a separate review that decides whether you may
post publicly. See "Operating before the audit is approved" below.

## The one-time connect flow

The connection is designed so the owner does it once, in about a minute:

1. The owner opens a connect page on your app (for example
   `/tiktok/connect/`) and enters **the MCP API key as the password**.
   Reusing the bearer key here means there is no second credential to
   manage.
2. The page calls an endpoint (for example `POST /api/tiktok-connect`)
   which creates an **HMAC-signed `state` value** (short-lived, e.g.
   10 minutes) and redirects to TikTok's OAuth authorisation.
3. The owner signs in to TikTok and approves the app with the scopes
   listed above.
4. TikTok redirects back to your callback (for example
   `/api/tiktok-callback`), which **exchanges the code for tokens on the
   server side**, encrypts the bundle, and stores it.
5. **Account-swap protection:** if a *different* TikTok account is already
   connected server-side, the callback refuses to silently replace it.
   One deployment serves one account; for a second account, run a second
   deployment with its own app credentials, env vars, and token store.
   That separation is a feature — nobody's token can be overwritten by
   accident.

## Setup, in order

1. **Merge and deploy the code.** Your host auto-deploys from the main
   branch. Important: an existing deployment does **not** pick up newly
   added environment variables — you will redeploy in step 5.
2. **Create/connect the Blob store** in your hosting project (on Vercel:
   the Storage tab). This injects the read/write token env var for
   Production and Preview automatically.
3. **Set the environment variables** (Production + Preview):

   | Variable | Value | Notes |
   |---|---|---|
   | `TIKTOK_MCP_API_KEY` | a long random string you invent | Both the MCP bearer key and the connect-page password. |
   | `TIKTOK_TOKEN_ENCRYPTION_KEY` | 64 hex characters | From `openssl rand -hex 32`. |
   | `TIKTOK_CLIENT_KEY` | your app's **production** client key | See the sandbox pitfall below. |
   | `TIKTOK_CLIENT_SECRET` | your app's **production** client secret | Move it directly from the portal into the host's env settings — see "Handling private logins and secrets". |
   | `BLOB_READ_WRITE_TOKEN` | (injected) | Comes from step 2; never set it by hand. |

   Optional: a cap for server-side video downloads (the reference uses
   `TIKTOK_MCP_MAX_VIDEO_MB`, default 256).

4. **Add the redirect URI in the TikTok developer portal.** Add your
   callback as an additional Login Kit redirect URI, for example
   `https://your-app.vercel.app/api/tiktok-callback`. Keep any existing
   redirect URI for a browser-based flow. Then read pitfall 1 before you
   assume this step is done: the change must be **Live in production** in
   the portal, not just present in a draft.
5. **Redeploy** the latest Production deployment so the new code and the
   new env vars go live together. Wait until the deployment shows Ready.
   Note pitfall 2: a manual redeploy can demand the account owner's own
   identity verification.
6. **Connect the account** via the connect page (see the flow above). The
   callback page confirms which account was connected.
7. **Verify** by calling `creator_info` through the MCP endpoint. In
   pre-audit mode you should see `connected: true`, the right username,
   and `public_privacy_allowed: false`.

## Chunk math (read this before you upload anything)

TikTok's `FILE_UPLOAD` initialisation takes `video_size`, `chunk_size`,
and `total_chunk_count`. The rules below are from TikTok's own
documentation (the "Send a Video File to TikTok" reference, section
"Chunk restrictions"). Getting them wrong produces errors such as
`invalid_params: The total chunk count is invalid` or
`invalid_params: The chunk size is invalid` — both of which look like
server problems but are arithmetic problems in your code.

- **`total_chunk_count` is `video_size / chunk_size` rounded DOWN**
  (floor), not up. The final chunk absorbs the remaining bytes.
- **The final chunk may be larger than `chunk_size`** — up to 128 MB —
  precisely so it can absorb that remainder.
- **A single chunk must have `chunk_size` equal to the whole file size.**
  In practice: any file up to 64 MB (the maximum size of one chunk)
  should be sent whole, in one chunk, with `chunk_size = video_size`
  and `total_chunk_count = 1`.
- Every chunk must be at least 5 MB (except a whole-file single chunk
  smaller than that) and at most 64 MB; a video can have 1 to 1,000
  chunks; chunks must be sent in order.
- When you send the chunks, the final chunk's `Content-Range` must run
  to the end of the file (`buffer.length - 1`). With a floor-based plan,
  capping the last chunk at `start + chunk_size` silently drops the
  file's tail.

A workable plan function:

```text
if video_size <= 64 MB:
    chunk_size = video_size
    total_chunk_count = 1
else:
    chunk_size = 10 MB
    total_chunk_count = floor(video_size / chunk_size)
    (the final chunk takes the rest, up to 128 MB)
```

Test the plan against a real account early, with real file sizes. Unit
tests built on the same wrong assumption as the code will happily pass
while TikTok rejects every upload — in the reference project, a
ceiling-based plan sat untested in an older browser flow for exactly
this reason and was only caught on the first live post.

## Operating before the audit is approved

Until your Content Posting API audit is approved, TikTok restricts an
unaudited client:

- Posts may only go to **private accounts**, and only with the privacy
  level `SELF_ONLY` (Only Me). The account owner can flip a post public
  manually in the TikTok app afterwards.
- If you try to post while the account is public, the API answers
  `unaudited_client_can_only_post_to_private_accounts`. That error
  means: **set the TikTok account to private in the TikTok app**, then
  retry. It is an account setting, not a code bug.
- Enforce the restriction in your server, not just in your docs: have
  `post_video` reject every privacy level other than `SELF_ONLY` until
  an explicit switch (the reference uses the env var
  `TIKTOK_ALLOW_PUBLIC_PRIVACY=true`) is set — and set it only after
  the audit is approved, never before.

There is also a second path that sidesteps the private-account rule
entirely — see the next section.

## The second door: upload to inbox (drafts)

Direct Post is not the only way in. The Content Posting API has a
second upload path that delivers the video as a **draft** to the
creator's TikTok inbox:

- **Endpoint:** `POST /v2/post/publish/inbox/video/init/`, scope
  `video.upload`.
- **The request body contains `source_info` only** — no `post_info`,
  no `privacy_level`. The creator writes the caption and chooses the
  visibility in the TikTok app, so there is nothing for your server to
  enforce or reject here.
- **The same `FILE_UPLOAD` chunk rules apply** — the initialisation
  takes the same `video_size`, `chunk_size`, and `total_chunk_count`,
  so reuse the plan from "Chunk math" above unchanged.
- **No audit gate and no private-account requirement.** According to
  TikTok's documentation, the restrictions in the previous section
  apply to Direct Post. This inbox path carries neither the audit
  requirement nor the rule that the account must be set to private —
  the account can stay public.
- **The creator finishes the post.** TikTok sends the creator an
  inbox notification; they open the draft in the TikTok app, add the
  caption, and post it themselves. Polling the usual status endpoint
  for the `publish_id` returns `SEND_TO_USER_INBOX` once the draft
  has been delivered.
- **Limit: at most 5 pending drafts per 24 hours.** Exceed it and the
  API answers `spam_risk_too_many_pending_share`. Finish or clear
  drafts as you go instead of letting them pile up.

This path is verified in practice, not just on paper: an upload
through it reached `SEND_TO_USER_INBOX` and sat in the creator's
inbox as a draft, with the account public the whole time.

**Which door should you use?** Before the audit, the draft path is
often the practical choice for your own accounts: no private-account
setting to flip, and the creator reviews every video in the app
before it goes out — the trade-off is that a human step in the app is
always required. Direct Post fits when posting must happen end to
end without opening the app and the account can be private, or once
the audit is approved and the restrictions are lifted.

## Pitfalls

All of these actually happen in practice. Read them before you start;
they are where the time goes.

### 1. The redirect URI gets stuck in a staging draft

Adding the redirect URI in the developer portal can leave the change
sitting in a **staging draft** only. The URI then *looks* present when
you inspect the portal, but TikTok rejects the OAuth flow with
`error=invalid_request`, `error_type=redirect_uri`.

**Fix:** submit the draft for review ("Submit for review", with a short
note explaining the change). The revision has to reach **Live in
production** before the flow works. In the reference setup TikTok put
the revision live immediately; either way, verify the status before
debugging your callback code.

### 2. New env vars need a redeploy — and a redeploy may need the owner

Environment variables added after a deployment do not apply to it.
Redeploy after setting them. Also note that a manual redeploy on some
hosts can trigger an **identity verification** (authenticator app or
recovery code). That is the account owner's personal verification: an
assistant must never try to bypass it, and the owner should expect to
be needed for two short moments during setup — this verification, and
the TikTok sign-in during connect.

### 3. Sandbox keys sitting in the production environment

During development it is easy to leave the app's **sandbox** client key
and secret in the Production (and Preview) env vars. Sandbox and
production are different credential pairs for the same app. If you
connect with the sandbox pair, the connection belongs to the wrong app
instance. Before connecting, confirm in the portal which pair is the
production pair, and check what is actually stored in your host's env.

### 4. A wrong saved login can block the whole connect flow

If the person connecting the account uses a browser (or an agent's
login helper) with a **saved login for the site that belongs to a
different account**, the sign-in can fail in a way that looks like a
TikTok error — for example "account does not exist" — while the real
problem is the stored credential. Login helpers typically fill the
saved username/password pair and cannot swap in a different identity
afterwards. Before starting the connect flow, make sure the saved
login for the domain is the account that is actually being connected —
including *which email address the TikTok account is registered with*,
which is not always the address the owner assumes. If it is wrong, have
the owner replace the saved login first (see the next section).

## Handling private logins and secrets

The connect flow involves the owner's real accounts. These principles
kept the setup safe, and they generalise to any agent-assisted setup:

- **Passwords go through a secure vault, never through chat.** The
  owner types a password into a secure entry surface; the value goes
  straight into the vault. The assistant never sees it, never repeats
  it, and never writes it to a file or a document.
- **One-time codes are fetched only on the owner's explicit request,**
  for the step that is currently waiting for them (for example, a
  six-digit code TikTok emails during sign-in), and are entered into
  that step immediately. They are never stored, never written to
  memory, and never reused.
- **Some steps belong to the owner alone.** Authenticator or recovery
  code verification (for example at a redeploy), identity verification,
  and similar checks are the owner's to complete. An assistant stops
  and asks; it never guesses a code and never works around the check.
- **App secrets move directly between the two systems that need them.**
  Read the client secret in the developer portal and type it into the
  host's env settings within the same session. It should never pass
  through chat, tickets, or documents — including this kind of guide,
  which is why you will only find placeholders here.
- **Generated keys are fine for the assistant to create** (the MCP
  bearer key and the token encryption key are new random values, not
  the owner's existing credentials), as long as they are stored only
  in the host's env settings and the client's secure configuration.

## Checklist

1. ☐ TikTok app created in the developer portal, approved and Live,
   with scopes `user.info.basic`, `video.publish`, `video.upload`.
2. ☐ MCP endpoint implemented (`POST /api/mcp`, Streamable HTTP /
   JSON-RPC 2.0, bearer-key auth, constant-time comparison) with the
   tools `creator_info`, `post_video`, `upload_draft`, and
   `post_status`.
3. ☐ Token storage in place: token bundle encrypted with AES-256-GCM
   in private object storage; refresh flow always writes back the
   rotated refresh token.
4. ☐ Hosting project created; Blob store connected.
5. ☐ Env vars set (Production + Preview): `TIKTOK_MCP_API_KEY`,
   `TIKTOK_TOKEN_ENCRYPTION_KEY`, `TIKTOK_CLIENT_KEY`,
   `TIKTOK_CLIENT_SECRET` — the **production** pair, not sandbox.
6. ☐ Redirect URI `https://your-app.vercel.app/api/tiktok-callback`
   added in the portal **and Live in production** (draft submitted for
   review).
7. ☐ The correct TikTok login is the one saved in the vault/browser
   for the connect step.
8. ☐ Redeploy done after the env vars were set (owner completed any
   identity verification) → deployment Ready.
9. ☐ Account connected once via the connect page (owner signed in and
   approved the app).
10. ☐ Verified with `creator_info`: `connected: true`, correct
    username, `public_privacy_allowed: false` while unaudited.
11. ☐ TikTok account set to **private** in the TikTok app, and a test
    post made with `SELF_ONLY` against the real account.
12. ☐ (Alternative to 11, no private account needed) A test upload
    made with `upload_draft` reached `SEND_TO_USER_INBOX` and was
    finished in the TikTok app. Remember the limit of 5 pending
    drafts per 24 hours.
13. ☐ Content Posting API audit submitted; flip
    `TIKTOK_ALLOW_PUBLIC_PRIVACY` only when it is approved.
14. ☐ Privacy policy updated to describe the encrypted server-side
    token storage (the old "tokens live in your browser" text no
    longer matches reality).
