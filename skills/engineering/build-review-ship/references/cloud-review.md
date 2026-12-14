# Cloud reviewers

Qoder Cloud Agents sessions, one per model. A session cannot override its agent's model, so each seat is its own agent.

## Set up your seats

Create one reviewer agent per model you want in the roster, plus one shared
environment that can mount a repository. Give the agents a naming convention you
can grep for — this file assumes `brs-reviewer-<seat>` and
`brs-review-environment` — and resolve their IDs at run time by name rather than
hardcoding them, because a recreated agent gets a new ID.

| Seat | Agent | Model |
|---|---|---|
| kimi | `brs-reviewer-kimi` | a strong general reviewer |
| glm | `brs-reviewer-glm` | a second vendor, for disagreement |
| deepseek | `brs-reviewer-deepseek` | a third vendor |
| qwen | `brs-reviewer-qwen` | a fourth vendor |

Roster: normal = one seat. Huge = all four.

The session tools are unprefixed in Qoder: `list_agents`, `list_environments`, `create_session`, `send_session_events`, `get_session`, `list_session_event_summaries`, `list_session_events`, `archive_session`. Add the host's MCP prefix only if it mounts them under one.

Before dispatch, call `list_agents` and `list_environments`
and match the names. Never invent an ID, and never paste a real ID back into
this file.

## Token

`create_session` needs `authorization_token` inline for a repository mount, and no vault reference exists for it. Ask the user to paste a **fine-grained GitHub token, Contents: Read only, scoped to the repositories under review**, once per session, and use it only in the `create_session` call. Never write it to a file, memory, a commit or a log line. If the user declines, run local reviewers only and say so.

## Before dispatch

Commit and push the branch the reviewers will read:

- on your own feature branch → commit and push that branch;
- on main or a shared branch → create `review/<date>-<slug>`, commit, push, then return to where you were with the working tree intact.

Never push main. Ask before pushing.

## Create the session

`create_session`:

```json
{
  "agent": "<id resolved from brs-reviewer-<seat>>",
  "environment_id": "<id resolved from brs-review-environment>",
  "title": "review <slug> <seat>",
  "resources": [
    {
      "type": "github_repository",
      "url": "https://github.com/<owner>/<repo>.git",
      "authorization_token": "<token the user pasted>",
      "mount_path": "/workspace/repo",
      "checkout": { "type": "branch", "name": "<branch>" }
    }
  ],
  "metadata": { "purpose": "build-review-ship review", "seat": "kimi" }
}
```

Creating a session does not send the message.

## Send the brief

`send_session_events` with one `user.message` event. The text is in `reviewer-briefs.md`.

## Poll

1. `get_session` and read `item.status`.
2. `list_session_event_summaries` with `order: "asc"`, `limit: 100`.
3. At `idle` or `terminated`, read the final output with `list_session_events`, `types: ["agent.message"]`, `order: "desc"`, `limit: 1`.
4. If the session asks for a tool confirmation, show the requested tool and action, then answer with a `user.tool_confirmation` event (`result: "allow"` or `"deny"`).

Give up after about 15 minutes: continue with local reviewers and say the cloud seat did not return.

## After the review

`archive_session` on each finished session so the session list stays readable.
