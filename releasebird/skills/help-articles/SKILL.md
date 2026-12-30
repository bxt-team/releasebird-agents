---
name: help-articles
description: "Create, update, translate and publish help center articles in Releasebird, for example from Markdown docs or recurring support questions. Use when the user mentions the help center, knowledge base or help articles in Releasebird."
---

# Help articles

1. `list_articles` first: update an existing article rather than adding a second one on the same topic.
2. One task per article. Title in the words a customer would search for, then the steps in order, then what to do if it doesn't work. Only describe behavior you can confirm in code, docs or existing articles.
3. New: `create_article` saves a draft; pass `collection_id` from `list_articles` if there is a fitting collection.
4. Change: `get_article`, edit, `update_article` with the complete new content. Keep every `<!-- rb:… -->` line exactly as it is. If the status is `PUBLIC`, the change is live immediately, so show it and ask first.
5. Translate: `update_article` with the same ID and another `language`; other languages stay unchanged.

`publish_article` makes it public. Only call it when the user asked for it and has seen the final text.

To find gaps, compare recurring questions from `list_conversations` with the existing articles and propose titles before writing.
