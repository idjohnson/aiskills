---
name: tryme-quizzes
description: Create, find, and edit TryMe quizzes using the trymemcp MCP server; use when a user wants to author or manage a TryMe quiz or troubleshoot quiz authentication.
---

# TryMe quizzes

Use the `trymemcp` MCP server at `https://trymemcp.tpk.pw/mcp` to create and edit quizzes. Discover the server's tools through the client's tool discovery if they are not already loaded. If the server is unavailable, ask the user to configure or enable it; do not pretend a quiz was saved.

## Authentication

Before creating or editing, use `get_me` to check the identity of the active credentials. If the user supplied a key, pass its raw value as the `api_key` tool argument; otherwise first try `get_me` without an argument, since the client or server may already provide credentials. If no working credentials are available, prompt the user for their TryMe API key. Prefer having them configure it privately as the MCP client's `X-API-Key` header and reconnect; if the client supports secure secret input, they can provide it there for the `api_key` argument. Explain that ordinary chat and tool arguments may be retained in history or logs. Never demand a key in ordinary chat or repeat, print, commit, or save it in files or examples.

The server resolves each credential type independently: explicit tool argument, incoming MCP HTTP header or cookie, then server environment default. `api_key` takes the raw key, not `X-API-Key: ...`, quotes, or a Bearer prefix. `authorization` and `tryme_session` are separate alternatives; conflicting credentials of different types can still be sent together. Do not change shared server defaults for an individual user.

If `get_me` or a quiz operation rejects authentication:

1. Report the sanitized status and error, without including credentials. Check that the entire raw key was copied, without a header name, quotes, or extra characters; the server trims leading and trailing whitespace.
2. Check that the key belongs to the intended TryMe account and environment, is active, and has not expired or been revoked. If the user has another working login, `list_api_keys` can help inspect key status; it does not recover the raw key. Ask them to create or obtain a new key if necessary. `create_api_key` requires existing authentication and returns `raw_key` only once; do not create or revoke keys without the user's approval.
3. Check whether an explicit argument is overriding the configured header, or whether stale `Authorization` or `tryme_session` credentials are also being forwarded. Ask the user to correct their private client configuration; do not ask them to disclose those credentials. Retry `get_me` after the correction, without repeated blind retries.
4. Distinguish an authentication failure from a permission error: a 403 may indicate that the authenticated user cannot edit this quiz; confirm ownership. For connection failures or upstream 5xx errors, use `healthcheck` and report the service problem instead of assuming the key is invalid. If the cause remains unclear, report the actual error and ask the user how they want to proceed.

For general key setup, point users to the TryMe app at `https://tryme.tpk.pw` and the repository's setup guide. Dev login is only appropriate if explicitly enabled and intended for the user's environment; do not assume it is available or use moderator privileges.

## Create a quiz

1. Ask for the subject, audience, number and type of questions, desired difficulty, and visibility if these are not clear. Agree on meaningful defaults with the user. Confirm whether the quiz should be public: `create_quiz` defaults to `is_public=true`.
2. Draft accurate questions and answers. The title must be 1-140 characters, description at most 1,000 characters, and there can be at most 40 questions. Each prompt is 1-1,000 characters and each answer is 1-500 characters.
3. For `multiple_choice`, give options with unique IDs (1-32 characters) and text (1-300 characters); `correct_answer` must be the ID of the correct option, not its text. For `write_in`, `correct_answer` is the canonical text and `accepted_answers` contains any additional acceptable answers.
4. Review the intended content and visibility with the user before calling `create_quiz`. Include the confirmed title, description, visibility, and full `questions` list. On success, report the returned ID and share slug if available; do not invent a link or claim success after an error.

Example question inputs (no credentials):

```json
[
  {
    "question_type": "multiple_choice",
    "prompt": "Which planet is closest to the Sun?",
    "options": [{"id": "a", "text": "Mercury"}, {"id": "b", "text": "Venus"}],
    "correct_answer": "a"
  },
  {
    "question_type": "write_in",
    "prompt": "What is the chemical symbol for water?",
    "correct_answer": "H2O",
    "accepted_answers": ["H₂O"]
  }
]
```

## Edit a quiz safely

1. Identify the quiz by ID or share slug. If necessary, use `list_quizzes` with `mine_only=true`, optionally filtering by `q` or `mode`; ask the user to choose if the result is ambiguous.
2. Call `get_quiz` with `slug_or_id` as a string and the same authenticated identity. Use the returned numeric `id` for `update_quiz`. Preserve the returned `title`, `description`, and `is_public` unless the user requests changes. Do not rely on defaults: an omitted description becomes empty and omitted visibility becomes public.
3. For a question edit, use `editable_questions`, not the player-facing `questions` list: player-facing questions omit answers. Construct the complete updated list in its existing order, retaining every untouched question's type, prompt, options, correct answer, and accepted answers; omit response-only fields such as `id` and `position`. Apply only the requested changes. If editable questions or any needed answers are missing, stop and ask the user for the missing information or the correct author credentials; never guess answers or replace unseen questions.
4. Review the changes with the user. Call `update_quiz` with the numeric `quiz_id`, full title, description, and visibility. Omit `questions` entirely for metadata-only edits; when editing questions, send the complete updated list, not just the changed question. An empty list is a request to replace the questions with none.
5. Inspect the returned result, or fetch the quiz again, and report the saved changes and any verification limitations. If the update fails, report the failure; do not claim it was applied.

## Other tools

- Discovery and play: `list_quizzes`, `get_quiz`, `submit_quiz`, `vote_quiz`, `get_my_scores`.
- Favourites: `list_favourites`, `add_favourite`, `reorder_favourites`, `remove_favourite`.
- Account and credentials: `get_me`, `update_me`, `list_api_keys`, `create_api_key`, `expire_api_key`, `get_auth_config`, `auth0_login`, `auth0_callback`, `dev_login`, `logout`.
- Operations and moderation: `healthcheck`, `claim_initial_moderator`, `list_users_for_moderation`, `ban_user`, `unban_user`, `list_quizzes_for_moderation`, `moderator_remove_quiz`.
- `delete_quiz` deletes an owned quiz. Confirm the specific quiz and obtain explicit approval before deletion. Never invoke moderation, key revocation, voting, submission, or other side effects merely as part of creating or editing.

Consult the live tool schemas for exact arguments and current constraints; surface validation errors such as 422 and correct the relevant input rather than treating them as authentication failures.
