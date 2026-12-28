---
name: n8n-node-configuration
description: "Configure n8n nodes: which fields an operation needs, which fields other settings show or hide, which get_node detail level to use. Use when setting node parameters (HTTP Request, Webhook, IF, Switch, Merge, Edit Fields, databases, Google Sheets, Slack, Schedule Trigger), when a native node could replace code, or for patchNodeField edits."
---

# n8n Node Configuration

Expert guidance for operation-aware node configuration with property dependencies.

---

## Configuration Philosophy

**Progressive disclosure**: Start with the required fields, then set every parameter that steers the behaviour

Configuration best practices:
- Use `get_node` with `detail: "standard"` as the default discovery pattern
- It covers most use cases with a 1-2K tokens response
- Set behaviour-steering parameters explicitly, even when the value equals the default: relying on defaults is a frequent cause of runtime errors

**Key insight**: Most configurations need only standard detail, not full schema!

---

## Core Concepts

### 1. Operation-Aware Configuration

**Not all fields are always required** - it depends on operation!

**Example**: Slack node
```javascript
// For operation='post'
{
  "resource": "message",
  "operation": "post",
  "select": "channel",    // Required for post
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},  // Required for post
  "messageType": "text",
  "text": "Hello!"        // Required for post
}

// For operation='update'
{
  "resource": "message",
  "operation": "update",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},  // Required for update too
  "ts": "1700000000.000100",  // Required for update (different!): timestamp of the message
  "messageType": "text",
  "text": "Updated!"      // Required for update
  // select NOT shown for update
}
```

**Key**: Resource + operation determine which fields are required!

### 2. Property Dependencies

**Fields appear/disappear based on other field values**

**Example**: HTTP Request node
```javascript
// Without a body
{
  "method": "GET",
  "url": "https://api.example.com"
  // sendBody is false: contentType, specifyBody, jsonBody not shown
}

// With a JSON body
{
  "method": "POST",
  "url": "https://api.example.com",
  "sendBody": true,       // contentType now visible!
  "contentType": "json",  // specifyBody now visible
  "specifyBody": "json",  // jsonBody now visible
  "jsonBody": "={{ { name: $json.name } }}"
}
```

**Mechanism**: displayOptions control field visibility

**Silent trap**: a POST without a body, or with a `body: {...}` object, is reported as valid but goes out empty. Compare your fields with the `visibleProperties` that `validate_node` returns; a field that is missing there is not used.

### 3. Progressive Discovery

**Use the right detail level**:

1. **get_node({detail: "standard"})** - DEFAULT
   - Quick overview (~1-2K tokens)
   - Required fields + common options
   - **Use first** - covers most needs

2. **get_node({mode: "search_properties", propertyQuery: "..."})** (for finding specific fields)
   - Find properties by name
   - Use when looking for auth, body, headers, etc.

3. **get_node({detail: "full"})** (complete schema)
   - All properties (~3-8K tokens)
   - Use only when standard detail is insufficient

---

## Configuration Workflow

### Standard Process

1. Identify node type and operation.
2. Use `get_node` (standard detail is default).
3. Configure required fields, then every parameter that steers the behaviour.
4. Validate configuration (`profile: "runtime"`).
5. If a field is unclear → `get_node({mode: "search_properties"})`.
6. Add optional fields as needed.
7. Validate again and compare your fields with `visibleProperties`.
8. Deploy, then test, document and go through the security checklist before activation. Validation alone is not enough.

### Example: Configuring HTTP Request

The loop in practice: start with the required fields (`method`, `url`, `authentication`), add the body fields (`sendBody` → `contentType` → `specifyBody` → `jsonBody`), then validate and compare your fields with the returned `visibleProperties`. `validate_node` does not report a missing or misplaced body. Full step-by-step walkthrough in **[OPERATION_PATTERNS.md](OPERATION_PATTERNS.md#worked-example-configuring-http-request-step-by-step)**.

---

## get_node Detail Levels

### Standard Detail (DEFAULT - Use This!)

**✅ Starting configuration**
```javascript
get_node({
  nodeType: "nodes-base.slack"
});
// detail="standard" is the default
```

**Returns** (~1-2K tokens):
- Required fields, resolved for the node's current typeVersion
- Operation list
- The settings inside `options` collections (n8n-mcp 2.97.0+): name + one line with nested field names, allowed
  values and when each applies — HTTP Request pagination and batching, Webhook raw body, Merge combine settings, …
- Metadata

**Use**: Most configuration needs. Read the options list before deciding a job needs a Code node.

### Full Detail (Use Sparingly)

**✅ When standard isn't enough**
```javascript
get_node({
  nodeType: "nodes-base.slack",
  detail: "full"
});
```

**Returns** (~3-8K tokens):
- Complete schema
- All properties
- All nested options

**Warning**: Large response, use only when standard insufficient

### Search Properties Mode

**✅ Looking for specific field**
```javascript
get_node({
  nodeType: "nodes-base.httpRequest",
  mode: "search_properties",
  propertyQuery: "auth"
});
```

**Use**: Find authentication, headers, body fields, etc.

### Decision Tree

1. Starting a new node config → `get_node` (standard).
2. Standard has what you need → configure with it. Otherwise continue. (On n8n-mcp 2.97.0+ standard also lists each
   `options` collection; a list cut at 25 settings says so.)
3. Looking for a specific field → `search_properties` mode. Otherwise continue.
4. Still need more → `get_node({detail: "full"})`.

**Dynamic properties**: when `standard` detail marks a property with `dynamicOptions: {methodName, methodType, dependsOn}`, its real values come from a live `loadOptions`/`listSearch` method, not from bundled docs — don't guess an ID for it. Resolve it with `n8n_explore_node_resources` (needs `N8N_MCP_ACCESS_TOKEN`, n8n 2.34+) and put the returned `value` in the config; `name` is display text only.

All six parameters are required and none are inferred from each other:

```javascript
n8n_explore_node_resources({
  nodeType: "n8n-nodes-base.googleSheets",  // LONG form
  version: 4.5,                              // the node typeVersion the method belongs to
  methodName: "getSheets",                   // copied verbatim from dynamicOptions
  methodType: "listSearch",                  // "listSearch" for resource locators, "loadOptions" for plain dropdowns
  credentialType: "googleSheetsOAuth2Api",
  credentialId: "c2",                        // from n8n_manage_credentials({action: "list"})
  currentNodeParameters: {                   // whatever dependsOn names, in its real shape
    documentId: {__rl: true, mode: "id", value: "1AbC…"}
  }
})
```

`dependsOn` names the parameters the method needs already chosen — pass them in `currentNodeParameters`, keeping resource-locator values in their `{__rl: true, mode, value}` shape, or the method returns nothing useful. `methodName` is case-sensitive and specific to the `nodeType` + `version` pair; a mismatch returns `OFFICIAL_MCP_ERROR` rather than an empty list.

---

## Property Dependencies Deep Dive

Fields have `displayOptions` visibility rules: `show`/`hide` blocks where multiple conditions are AND'd and multiple values are OR'd (e.g. `jsonBody` shows when `sendBody=true` AND `contentType="json"` AND `specifyBody="json"`). The three recurring patterns are the boolean toggle (sendBody → contentType), the operation switch (post vs update show different fields), and type selection (string vs boolean conditions). To find what controls a field, use `get_node({mode: "search_properties", propertyQuery: "..."})` or `get_node({detail: "full"})` — especially when validation flags a field you don't see.

Mechanism details, all four dependency patterns, complex flows, nested dependencies, and troubleshooting are in **[DEPENDENCIES.md](DEPENDENCIES.md)** (quick-reference recap under [Quick Reference: displayOptions and Common Dependency Patterns](DEPENDENCIES.md#quick-reference-displayoptions-and-common-dependency-patterns)).

---

## Common Node Patterns

### Pattern 1: Resource/Operation Nodes

**Examples**: Slack, Google Sheets, Airtable

**Structure**:
```javascript
{
  "resource": "<entity>",      // What type of thing
  "operation": "<action>",     // What to do with it
  // ... operation-specific fields
}
```

**How to configure**:
1. Choose resource
2. Choose operation
3. Use get_node to see operation-specific requirements
4. Configure required fields, then every parameter that steers the behaviour

### Pattern 2: HTTP-Based Nodes

**Examples**: HTTP Request (the Webhook node uses `httpMethod` and `path` instead of `method` and `url`)

**Structure**:
```javascript
{
  "method": "<HTTP_METHOD>",
  "url": "<endpoint>",
  "authentication": "<type>",
  // ... method-specific fields
}
```

**Dependencies**:
- POST/PUT/PATCH → set `sendBody: true`
- sendBody=true → `contentType`, `specifyBody` and `jsonBody` (JSON) or `bodyParameters` (fields) required
- authentication != "none" → credentials required

**Critical: credentials block, node id, typeVersion**
- **Never set a placeholder credential ID** (e.g. `"id": "REPLACE_ME"`) — n8n's UI renders a permanently disabled credential selector for unknown IDs. Omit the `credentials` block when the real ID is unknown; the user then gets a normal clickable dropdown.
- **Node `id` must be a UUID v4**, not a readable slug — the frontend binds forms and the credential component to it.
- **Don't hardcode old `typeVersion` values** — verify the current version with `get_node` (httpRequest is 4.4+).

### Pattern 3: Database Nodes

**Examples**: Postgres, MySQL, MongoDB

**Structure**:
```javascript
{
  "operation": "<executeQuery|insert|update|deleteTable>",  // Postgres, MySQL; MongoDB has its own names
  // ... operation-specific fields
}
```

**Dependencies** (Postgres; look other database nodes up with `get_node`):
- operation="executeQuery" → query required, values for `$1, $2` in `options.queryReplacement`
- operation="insert" → schema + table (resource locators) + columns (resourceMapper) required
- operation="update" → schema + table + columns with `matchingColumns` (they select the rows) required

**Critical: Write operations may return 0 items**
- INSERT, UPDATE, DELETE can produce 0 n8n output items, depending on the node and operation (raw query execution reliably returns 0 result rows; some database nodes return the affected rows)
- Set `alwaysOutputData: true` on write-operation nodes to keep downstream chains alive, but not on a node with an error output (`onError: "continueErrorOutput"`): before n8n 3.0 a failed write then also sends an empty item down the success path
- Downstream nodes should use `$('UpstreamNode').all()` instead of `$input` if they need data

### Pattern 4: Conditional Logic Nodes

**Examples**: IF, Switch, Merge

**Structure**:
```javascript
{
  "conditions": {
    // version: 2 for IF and Filter 2.2, 3 for 2.3, 4 for 2.4 (Switch 3.2, 3.4, 3.5)
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.field }}",
        "rightValue": "...",  // Only for binary operators
        "operator": {"type": "<type>", "operation": "<operator>"}
      }
    ]
  }
}
```

**Dependencies**:
- Binary operators (equals, contains, etc.) → leftValue + rightValue
- Unary operators (empty, notEmpty, true, false, exists, notExists) → leftValue only + `"singleValue": true` in `operator`

This is the shape for IF / Filter v2+ and Switch v3+ (there inside each rule). The old form `conditions.string[{value1, operation, value2}]` is not evaluated by IF v2: the node always takes the true branch.

---

## Operation-Specific Configuration

Required fields shift with resource + operation: Slack `post` needs `select`+`channelId`+`text`, but `update` needs `channelId`+`ts`+`text`, and `channel/create` needs `channelId` (here a plain string with the new channel's name). HTTP `GET` uses `sendQuery`+`queryParameters`; `POST` needs `sendBody`+`contentType`+`specifyBody`+`jsonBody`. IF binary operators (`equals`) need `leftValue`+`rightValue`; unary (`empty`) need only `leftValue` plus `singleValue: true`. Concrete configs for each in **[OPERATION_PATTERNS.md](OPERATION_PATTERNS.md#operation-specific-configuration-examples)**.

---

## Handling Conditional Requirements

Some fields are required only under certain conditions: HTTP `jsonBody` is needed when `sendBody=true` AND `contentType="json"` AND `specifyBody="json"`; IF `singleValue` must be `true` when the operator is unary (`empty`, `notEmpty`, `true`, `false`, `exists`, `notExists`); set it yourself, auto-sanitization only adds it to nodes that an operation of `n8n_update_partial_workflow` touches. Discover conditional requirements by reading the validation error, searching the property (`get_node({mode: "search_properties"})`), or comparing your fields with `visibleProperties`. Worked discovery examples in **[DEPENDENCIES.md](DEPENDENCIES.md#handling-conditional-requirements)**.

---

## Node-Specific Configuration Notes

### SplitInBatches v3

```javascript
{
  "batchSize": 100,  // Number of items per batch
  "options": {}
}
```

**Output wiring**:
- `main[0]` (done) → Connect to downstream processing. It carries all items the loop body sent back; a Limit 1 here would drop all but the first
- `main[1]` (each batch) → Connect to loop body, then loop back to SplitInBatches input

See the n8n Workflow Patterns skill for detailed loop and nested loop patterns.

### Google Sheets Node

**Append writes in bulk**: `append` sends all input items in one write request (plus reads for the header row), so 100 items do not mean 100 write requests. A loop over single items does cause one request per item: pass all items to the node at once.

**Formula columns**: Do not use `append` on sheets with formula columns without checking it on a copy of the sheet first: it can overwrite formulas. The safe way is to use HTTP Request with Google Sheets API `values.update` (PUT) method and a `googleApi` credential.

---

## Configuration Anti-Patterns

### ❌ Don't: Over-configure Upfront

**Bad**:
```javascript
// Adding every possible field
{
  "method": "GET",
  "url": "...",
  "sendQuery": false,
  "sendHeaders": false,
  "sendBody": false,
  "timeout": 10000,
  "ignoreResponseCode": false,
  // ... 20 more optional fields
}
```

**Good**:
```javascript
// Required fields plus what steers the behaviour of this request
{
  "method": "GET",
  "url": "...",
  "authentication": "none"
}
// Add the parameters that matter here (query, headers, pagination, error handling) and set them explicitly
```

### ❌ Don't: Skip Validation

**Bad**:
```javascript
// Configure and deploy without validating
const config = {...};
n8n_update_partial_workflow({...});  // YOLO
```

**Good**:
```javascript
// Validate before deploying
const config = {...};
const result = validate_node({nodeType: "...", config, profile: "runtime"});
// Also check that every field you set appears in result.visibleProperties
if (result.valid) {
  n8n_update_partial_workflow({...});
}
```

### ❌ Don't: Ignore Operation Context

**Bad**:
```javascript
// Same config for all Slack operations
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},
  "messageType": "text",
  "text": "..."
}

// Then switching operation without updating config
{
  "resource": "message",
  "operation": "update",  // Changed
  "select": "channel",    // Not a field of update!
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},
  "messageType": "text",
  "text": "..."
  // Missing: ts (required for update)
}
```

**Good**:
```javascript
// Check requirements when changing operation
get_node({
  nodeType: "nodes-base.slack"
});
// See what update operation needs (ts in addition to channelId, no select)
```

---

## Surgical Field Edits with patchNodeField

When you need to edit a specific string inside a node field — rather than replacing the whole field — use `patchNodeField` in `n8n_update_partial_workflow`. This is especially useful for:

- Editing code inside Code nodes without re-transmitting the full code block
- Updating URLs or text in large HTML email templates
- Fixing typos in JSON bodies or long text fields

```javascript
// Instead of replacing the entire jsCode field:
n8n_update_partial_workflow({
  id: "wf-123",
  operations: [{
    type: "patchNodeField",
    nodeName: "Code",
    fieldPath: "parameters.jsCode",
    patches: [{find: "const limit = 10;", replace: "const limit = 50;"}]
  }]
})
```

`patchNodeField` is strict — it errors if the find string isn't found or matches multiple times (unless `replaceAll: true`). This prevents accidental silent failures during configuration updates. See the n8n MCP Tools Expert skill for full syntax and examples.

---

## Best Practices

### Do

1. **Start with get_node (standard detail)**
   - ~1-2K tokens response
   - Covers most configuration needs
   - Default detail level

2. **Validate iteratively**
   - Configure → Validate → Fix → Repeat
   - Several iterations are normal
   - Read validation errors carefully

3. **Use search_properties mode when stuck**
   - If field seems missing, search for it
   - Understand what controls field visibility
   - `get_node({mode: "search_properties", propertyQuery: "..."})`

4. **Respect operation context**
   - Different operations = different requirements
   - Always check get_node when changing operation
   - Don't assume configs are transferable

5. **Use auto-sanitization as a safety net**
   - Operator structure fixed automatically, but only on nodes that an operation of `n8n_update_partial_workflow` touches (`addNode`, `updateNode`, `patchNodeField`)
   - `n8n_create_workflow` stores the node as given, and updates to other nodes leave it as it is
   - Still write `singleValue: true` for unary operators yourself, and never for binary ones
   - IF/Filter/Switch metadata (`conditions.options`) added under the same condition

### ❌ Don't

1. **Jump to detail="full" immediately**
   - Try standard detail first
   - Only escalate if needed
   - Full schema is 3-8K tokens

2. **Configure blindly**
   - Always validate before deploying
   - Understand why fields are required
   - Use search_properties for conditional fields

3. **Copy configs without understanding**
   - Different operations need different fields
   - Validate after copying
   - Adjust for new context

4. **Fight auto-sanitization**
   - Write the operator structure correctly once, then don't undo what auto-sanitization adds
   - Focus on business logic
   - It does not add missing required fields

---

## Native Nodes for Data Jobs

The job-to-node table in **[NATIVE_NODES.md](NATIVE_NODES.md#which-node-for-which-job)** picks the node; the same file has each one's
`parameters` JSON and traps. The traps that bite most:

- **Summarize** — `fieldsToSplitBy` is one comma-separated string; outputs are named `sum_amount`, `count_id`, …
- **Split Out** — `include` defaults to `noOtherFields`: the parent's fields are dropped unless you keep them.
- **Merge** — `combineByFields` + `joinMode` (`keepMatches`, `keepNonMatches`, `enrichInput1`, …); `numberInputs` only on
  append / SQL / position / choose-branch modes.
- **Compare Datasets** — four outputs in fixed order: in A only, same, different, in B only.
- **Remove Duplicates** — `removeItemsSeenInPreviousExecutions` dedupes across runs (v2), replacing static-data Code.
- **Date & Time** — set `options.includeInputFields: true`, or only the new date field survives.
- **HTTP Request pagination** — always `limitPagesFetched: true` + `maxRequests`; an object body arrives as one item per page.
- **Crypto** — use typeVersion 2: HMAC and signing secrets come from a `crypto` credential (v1 kept them in the JSON).
- **Node settings** — `executeOnce`, `alwaysOutputData`, `notes` / `notesInFlow` sit next to `parameters`, not inside it.

---

## Silent-Failure Gotchas by Node Family

Some misconfigurations pass `validate_node` and `validate_workflow` clean, run without error, and quietly do the wrong thing — `get_node` shows the fields exist but not what happens when you omit them. The high-frequency ones:

- **Switch** — no `options.fallbackOutput` ⇒ unmatched items silently dropped.
- **Merge** — `numberInputs` defaults to 2 (extra sources drop; `numberOfInputs` is not a field and is ignored); `useDataOfInput` is 1-indexed, the target input of a connection is 0-indexed (`useDataOfInput: "N"` is fed by `targetIndex: N-1`, stored as `index` in the connection entry; `main[idx]` is the output of the source).
- **Database** — `{{ }}` interpolation into `parameters.query` is SQL injection; use `$1/$2` placeholders + `options.queryReplacement`.
- **Slack** — Block Kit must be wrapped `={{ { "blocks": ... } }}` or it posts as plain text.
- **Webhook / Respond** — `options.responseCode` defaults to 200 even on error branches; a top-level `responseCode` is ignored.
- **Schedule Trigger** — timezone is workflow-level (Workflow Settings), not per-rule; without it the instance default applies (America/New_York if `GENERIC_TIMEZONE` is unset).

Full symptom/cause/fix detail (in JSON + `n8n_update_partial_workflow` terms) in **[NODE_FAMILY_GOTCHAS.md](NODE_FAMILY_GOTCHAS.md)**.

---

## Detailed References

For comprehensive guides on specific topics:

- **[DEPENDENCIES.md](DEPENDENCIES.md)** - Deep dive into property dependencies and displayOptions
- **[OPERATION_PATTERNS.md](OPERATION_PATTERNS.md)** - Common configuration patterns by node type
- **[NATIVE_NODES.md](NATIVE_NODES.md)** - Configs for the native nodes that replace Code (transform, dedupe, diff, dates, pagination, HMAC, files) and node settings
- **[NODE_FAMILY_GOTCHAS.md](NODE_FAMILY_GOTCHAS.md)** - Silent runtime traps by family (Switch, Merge, Database, Slack, Webhook, Schedule)

---

## Summary

**Configuration Strategy**:
1. Start with `get_node` (standard detail is default)
2. Configure required fields for the operation, then every parameter that steers the behaviour
3. Validate configuration (`profile: "runtime"`) and compare your fields with `visibleProperties`
4. Search properties if stuck
5. Iterate until valid
6. Deploy, then test before activation

**Key Principles**:
- **Operation-aware**: Different operations = different requirements
- **Progressive disclosure**: Start with the required fields, then set what steers the behaviour
- **Dependency-aware**: Understand field visibility rules
- **Validation-driven**: Let validation guide configuration

**Related Skills**:
- **n8n MCP Tools Expert** - How to use discovery tools correctly
- **n8n Validation Expert** - Interpret validation errors
- **n8n Expression Syntax** - Configure expression fields
- **n8n Workflow Patterns** - Apply patterns with proper configuration
