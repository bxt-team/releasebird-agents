---
name: release-notes
description: "Write, translate, update and publish Releasebird release notes, for example from Git commits or merged pull requests. Use when the user asks for release notes, a changelog entry or a product update in Releasebird."
---

# Release notes

1. Collect what changed. In a repository: commits or pull requests since the last release tag. Otherwise ask for the list.
2. Read one or two recent entries with `list_release_notes` and `get_release_note` and match their tone, length and language.
3. Write for the people using the product: what they can do now, and where to find it. Leave out refactoring, internal names and ticket numbers. Group small fixes in one short list. Don't promise anything the changes don't show.
4. Save with `create_release_note`. It is a draft until it is published.
5. More languages: call `update_release_note` with the same ID and `language`, once per language that `get_workspace` lists. Other languages stay unchanged.

Existing entries: read with `get_release_note` first and keep every `<!-- rb:… -->` line exactly as it is. If the status is `PUBLISHED`, changes are live immediately, so ask first.

`publish_release_note` makes the entry visible to all users at once. Only call it when the user asked for it and has seen the final text.
