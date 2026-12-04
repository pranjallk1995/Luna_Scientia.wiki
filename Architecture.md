## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Eurekia/raw/main/docs/luna-ecosystem.svg)

A React page and its gateway (18508) talk to a FastMCP and REST service (18008). Sentia provides PostgreSQL with
pgvector, sign-in, the proxy and the embedding model. Each person has their own schema, `u_<id>`.

### Building a chapter

A LangGraph workflow asks the assistant for an outline (chapters, subtopics, questions), then each chapter in full:
explanations, key points and a recap, an answer to every question, tables, charts or step diagrams, images, and
reference links. Missing parts, lists of questions and links that do not exist are sent back. Nothing is stored until
the entry is complete. Drafts last 30 days. Images are downloaded and kept with the entry; only public addresses are
fetched.

### Pictures

An entry's picture is in Luna Visia; Eurekia keeps its public address. A stored entry without one answers with an
`image_hint`, and the assistant generates it and calls `update_entry_image`. An assistant that cannot generate
images calls `draw_entry_image`, and the reader has a **Draw a picture** button, with an optional scene: Luna Sentia's
image model draws it on this machine (Sentia 2.3.0 or later), in the look every entry's picture shares, and it is
stored in Visia tagged "luna eurekia". `SENTIA_IMAGEGEN_URL` blank turns this off.

### Search

An entry is split at its headings into passages of up to 1,200 characters. Words work at once; a background worker
embeds passages with `qwen3-embedding:0.6b` through Sentia and retries if the model is away. Cosine similarity and full
text are fused with Reciprocal Rank Fusion.

### Data model

| Table | Holds |
| --- | --- |
| `entries` | Chapters and summaries, with tags and source |
| `passages` | An entry's searchable parts, with embedding and text index |
| `drafts` | Entries still being built |
| `images` | Downloaded images, with their draft or entry |
