---
name: birchseek
description: How to drive BirchSeek through its MCP tools. Use when the user asks to research keywords, write, review, approve, schedule or publish an article with BirchSeek, or to check a BirchSeek pipeline run.
---

# Work with BirchSeek

BirchSeek writes SEO articles in a pipeline of eight steps. Four steps are gates. Each gate waits for an approval. You drive the run with the `birchseek` MCP tools.

## Before you start

1. Call `get_project`. Read `credits`, `credit_costs`, `active_runs` and `max_active_runs`.
2. Tell the user what the work costs in credits before you start it. Never plan more runs than the credits cover, and never start more runs than `max_active_runs` allows.
3. If `publish` is not in your token's scopes, you can take an article to the publish gate and no further. Tell the user this before you start.

## The loop

1. Start the run with `start_pipeline_run`.
2. Call `get_pipeline_run`. Read `next_action.kind`.
3. Do the move that `next_action` names. Then go back to step 2.
4. Stop when `next_action.kind` is `done`.

Do what `next_action` says. Do not guess the move from the gate name.

| `next_action.kind` | Your move |
| --- | --- |
| `wait` | Wait, then call `get_pipeline_run` again |
| `approve_gate` | Call `approve_gate` with the gate name and the payload in `payload_schema` |
| `resolve_claims` | Call `get_article_claims`, then `resolve_claim` for each open claim |
| `edit_draft` | Call `regenerate_section` or `update_article_body` |
| `edit_brief` | Call `approve_gate` with an edited `section_plan`, or `reject_gate` with a note |
| `reject_gate` | Call `reject_gate` with a note |
| `retry_run` | Call `retry_pipeline_run` |
| `blocked` | Stop. Read `blocking_reasons` and tell the user what a person must do. Do not try the call again |
| `done` | Stop |

## Gates

| Gate | Payload |
| --- | --- |
| `topic_approval` | `{opportunity_id}` |
| `brief_approval` | `{}`, or `{section_plan, meta_options}` to edit |
| `draft_review` | `{}` |
| `publish_approval` | `{connector_id, publish_date?, slug_override?}` |

Show the user the topic, the brief and the draft before you approve each one, unless the user told you to approve that gate for them.

## The quality bar

BirchSeek checks the bar at `draft_review` and again at `publish_approval`:

- content score 70 or higher
- SEO score 80 or higher
- no critical SEO issues
- no open claims

When a gate refuses, fix the article with `resolve_claim`, `regenerate_section` or `update_article_body`. Never try to approve around the bar. Never cut a true claim only to make the check pass. Replace its source, or ask the user.

## Publishing

Before you call `publish_article` or approve `publish_approval`, show the user this text and wait for a clear "yes":

> Publish "<article title>" to <connector name> (<site URL>) <now | on DATE>? This makes the article public on your site. Reply "yes" to publish.

Do not publish when the user did not answer, or answered with anything other than a yes.

## What you must not do

- Never approve, start or change an off-domain placement. A person does that in BirchSeek.
- Never ask the user for a token in the chat. The user connects BirchSeek with `/mcp`, or puts a token in the server config.
- Never retry a call that answered `blocked`, `insufficient_scope` or `quota_exceeded`.

## Help

- Setup: https://birchseek.com/docs/mcp-claude-code/
- Safe publishing: https://birchseek.com/docs/safe-agentic-publishing/
- All tools: https://birchseek.com/docs/mcp/
