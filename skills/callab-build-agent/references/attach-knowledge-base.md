# Attaching knowledge bases to an agent

There is no dedicated attach tool. An agent's knowledge bases are entries in its
`global_tools` list, one per knowledge base, which `update_agent` writes through `extra`.

1. `get_agent` and keep its current `global_tools` array (it may hold other tools).
2. Remove any existing entry with `"type": "knowledge_base"` if you are replacing the
   selection, then add one entry per knowledge base:

```json
{
  "type": "knowledge_base",
  "name": "knowledge_base_<name lowercased, non-alphanumerics as _>",
  "title": "<knowledge base name>",
  "description": "<knowledge base name>",
  "prompt": "",
  "knowledge_base_id": "<id>"
}
```

   Names must be unique: suffix `_2`, `_3` when two slugs collide.
3. Also set `knowledge_base_id` to the first selected id (or null when none); the
   Advisor and evaluations still read that field.
4. Tell the user which knowledge bases will be attached (and any being replaced) and get
   a yes, then `update_agent` with
   `extra: { "global_tools": [...], "knowledge_base_id": "<id>" }`.

Flow agents (`prompt_type: "flow"`) attach knowledge per node instead; do not add these
entries to a flow agent.
