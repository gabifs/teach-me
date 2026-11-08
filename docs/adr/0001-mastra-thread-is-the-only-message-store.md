# The Mastra thread is the only message store

Each Workspace's conversation lives only in its Mastra thread (`thread = workspace.id`, `resource = learner.id`, in the `mastra` Postgres schema). There is no `messages` table of our own. The chat UI reads history through Mastra's memory API, and Lesson and Mission cards render from the `create_lesson` and `propose_mission` tool parts, with live state looked up in our own tables by the ids those tools return. A mirrored table would mean two writes per message and a copy that can drift from what the Teacher actually saw. We accept that display history is tied to Mastra's storage format, and that `read_lesson` results are stripped from the thread, so they never appear in the chat. Decided in [What is the data model, including how expanded Missions keep their history?](https://github.com/gabifs/teach-me/issues/10).

## Consequences

- Token usage per turn lives in our `turn_usage` table, keyed by the Mastra assistant message id.
- Deleting a Workspace must also call `memory.deleteThread`, because no foreign key reaches into the `mastra` schema.
- Never query the `mastra` schema with raw SQL. If Mastra changes its storage format, the chat display is migrated through Mastra's API.
