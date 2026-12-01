# Prompt change and constraint audit

Automated checks are necessary but do not establish semantic equivalence; human confirmation remains required.

| Variant | Change | Constraint retained | New requirement | Human check |
|---|---|---|---|---|
| P1 | Synonyms, sentence form, and instruction tone | Intended: yes | Intended: no | Confirm every paraphrase has equal force |
| P2 | Reordered into four numbered stages | Intended: yes | Intended: no | Confirm reordering does not prime a different analysis |

## Automated checks

```json
[
  {
    "variant": "P0",
    "required_fields_present": true,
    "node_types_present": true,
    "edge_types_present": true,
    "vuln_types_present": true,
    "top_fields_present": true,
    "source_placeholder_count": 1,
    "chunk_placeholder_count": 1,
    "schema_reference": "archived Draft 2020-12 CSG_SCHEMA"
  },
  {
    "variant": "P1",
    "required_fields_present": true,
    "node_types_present": true,
    "edge_types_present": true,
    "vuln_types_present": true,
    "top_fields_present": true,
    "source_placeholder_count": 1,
    "chunk_placeholder_count": 1,
    "schema_reference": "archived Draft 2020-12 CSG_SCHEMA"
  },
  {
    "variant": "P2",
    "required_fields_present": true,
    "node_types_present": true,
    "edge_types_present": true,
    "vuln_types_present": true,
    "top_fields_present": true,
    "source_placeholder_count": 1,
    "chunk_placeholder_count": 1,
    "schema_reference": "archived Draft 2020-12 CSG_SCHEMA"
  }
]
```

Schema note: the production P0 code does not reference an external JSON Schema; it uses prompt constraints plus a minimal runtime `nodes`/`edges` check. The experiment records this limitation rather than claiming an unavailable schema is shared.