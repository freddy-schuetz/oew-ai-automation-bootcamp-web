# Error Catalog

Comprehensive catalog of n8n validation errors with real examples and fixes.

---

## Error Types Overview

Common validation errors by priority:

| Error Type | Priority | Severity | Auto-Fix |
|---|---|---|---|
| missing_required | Highest | Error | ❌ |
| invalid_value | High | Error | ❌ |
| type_mismatch | Medium | Error | ❌ |
| invalid_expression | Medium | Error | ❌ |
| invalid_reference | Low | Error | ❌ |
| operator_structure | Lowest | Not flagged | ✅ only on nodes touched by `n8n_update_partial_workflow` |

> **operator_structure** is no longer a validation finding (n8n-mcp ≥ 2.63.0). Both the raw and the normalized shape validate clean, which does not mean that both run; the sanitizer just adds the canonical form on nodes that an operation of `n8n_update_partial_workflow` touches (not on create). See section 9.

---

## Errors (Must Fix)

### 1. missing_required

**What it means**: Required field is not provided in node configuration

**When it occurs**:
- Creating new nodes without all required fields
- Copying configurations between different operations
- Switching operations that have different requirements

**Most common validation error.** In practice the message reads **`Required property 'X' cannot be empty`** (e.g. `Required property 'URL' cannot be empty`, or `Code cannot be empty` for an empty Code node) — using the field's display name. This is a genuine error under every profile: n8n's own publish validation rejects these identically. It is *not* a false positive, even on templates where the field was stripped.

#### Example 1: Slack Channel Missing

**Error**:
```json
{
  "type": "missing_required",
  "property": "select",
  "message": "Required property 'Send Message To' cannot be empty",
  "fix": "Provide a valid value for select"
}
```

**Broken Configuration**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "messageType": "text",
  "text": "Hello!"
  // Missing: select (reported) and channelId (NOT reported)
}
```

**Fix**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",  // ✅ Added required field
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},  // ✅ Set it too: validation does not report it when missing
  "messageType": "text",
  "text": "Hello!"
}
```

**How to identify required fields**:
```javascript
// Use get_node to see what's required
const info = get_node({
  nodeType: "nodes-base.slack"
});
// Check properties marked as "required": true
```

#### Example 2: HTTP Request Missing URL

**Error**:
```json
{
  "type": "missing_required",
  "property": "url",
  "message": "URL is required for HTTP Request",
  "node": "HTTP Request",
  "path": "parameters.url"
}
```

**Broken Configuration**:
```javascript
{
  "method": "GET",
  "authentication": "none"
  // Missing: url
}
```

**Fix**:
```javascript
{
  "method": "GET",
  "authentication": "none",
  "url": "https://api.example.com/data"  // ✅ Added
}
```

#### Example 3: Database Query Missing Connection

**Error**:
```json
{
  "type": "missing_required",
  "property": "query",
  "message": "SQL query is required",
  "node": "Postgres",
  "path": "parameters.query"
}
```

**Broken Configuration**:
```javascript
{
  "operation": "executeQuery"
  // Missing: query
}
```

**Fix**:
```javascript
{
  "operation": "executeQuery",
  "query": "SELECT * FROM users WHERE active = true"  // ✅ Added
}
```

#### Example 4: Conditional Fields

**Error**:
```json
{
  "type": "missing_required",
  "property": "genericAuthType",
  "message": "Required property 'Generic Auth Type' cannot be empty",
  "fix": "Provide a valid value for genericAuthType"
}
```

**Broken Configuration**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com/data",
  "authentication": "genericCredentialType"
  // Missing: genericAuthType (required when authentication=genericCredentialType)
}
```

**Fix**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com/data",
  "authentication": "genericCredentialType",
  "genericAuthType": "httpHeaderAuth"  // ✅ Added conditional required field
}
```

**Not reported: a missing request body.** With `sendBody: true`, validation says valid even when no body is set or when the body sits in a `body` field. The request then goes out empty. Correct form:
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/create",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: $json.name, email: $json.email } }}"  // ✅ Not "body"
}
```

---

### 2. invalid_value

**What it means**: Provided value doesn't match allowed options or format

**When it occurs**:
- Using wrong enum value
- Typos in operation names
- Invalid format for specialized fields (emails, URLs, channels)

**Second most common error**

> **This fires only for an *explicitly wrong* value.** Omitting `operation` on a multi-resource node (Gmail, Telegram, Slack, Google Drive, Discord, Notion, …) no longer produces a fabricated "Invalid value for 'operation'" error (n8n-mcp ≥ 2.63.0) — the validator now resolves the correct per-resource default first. Expression values (`=...`) and dynamically-loaded option lists are also skipped. Under the `minimal` profile the operation enum check is not run at all.

#### Example 1: Invalid Operation

**Error**:
```json
{
  "type": "invalid_value",
  "property": "operation",
  "message": "Operation must be one of: post, sendAndWait, update, delete, getPermalink, search, schedule, getManyScheduled, deleteScheduled",
  "current": "send",
  "allowed": ["post", "sendAndWait", "update", "delete", "getPermalink", "search", "schedule", "getManyScheduled", "deleteScheduled"]
}
```

**Broken Configuration**:
```javascript
{
  "resource": "message",
  "operation": "send"  // ❌ Invalid - should be "post"
}
```

**Fix**:
```javascript
{
  "resource": "message",
  "operation": "post"  // ✅ Use valid operation
}
```

#### Example 2: Invalid HTTP Method

**Error**:
```json
{
  "type": "invalid_value",
  "property": "method",
  "message": "Method must be one of: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS",
  "current": "FETCH",
  "allowed": ["GET", "POST", "PUT", "PATCH", "DELETE", "HEAD", "OPTIONS"]
}
```

**Broken Configuration**:
```javascript
{
  "method": "FETCH",  // ❌ Invalid
  "url": "https://api.example.com"
}
```

**Fix**:
```javascript
{
  "method": "GET",  // ✅ Use valid HTTP method
  "url": "https://api.example.com"
}
```

#### Example 3: Invalid Channel Format

**Error**:
```json
{
  "type": "invalid_configuration",
  "property": "channelId",
  "message": "Expected object but got string",
  "fix": "Ensure channelId follows the expected structure for resourceLocator type. Example: {\"mode\":\"id\",\"value\":\"abc123\"}"
}
```

**Broken Configuration**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": "General",  // ❌ Plain string
  "messageType": "text",
  "text": "Hello!"
}
```

**Fix**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},  // ✅ Resource locator object
  "messageType": "text",
  "text": "Hello!"
}
```

#### Example 4: Invalid Enum with Case Sensitivity

**Error**:
```json
{
  "type": "invalid_value",
  "property": "resource",
  "message": "Resource must be one of: channel, message, user, file",
  "current": "Message",
  "allowed": ["channel", "message", "user", "file"]
}
```

**Note**: Enums are case-sensitive!

**Broken Configuration**:
```javascript
{
  "resource": "Message",  // ❌ Capital M
  "operation": "post"
}
```

**Fix**:
```javascript
{
  "resource": "message",  // ✅ Lowercase
  "operation": "post"
}
```

---

### 3. type_mismatch

**What it means**: Value is wrong data type (string instead of number, etc.)

**When it occurs**:
- Hardcoding values that should be numbers
- Using expressions where literals are expected
- JSON serialization issues

**Common error**

> **Not always reported.** `validate_node` accepts numbers and booleans written as strings on several nodes (checked with n8n-mcp 2.105.0: Postgres `limit: "100"`, HTTP Request `sendHeaders: "true"`). Write the correct type even when validation is clean.

#### Example 1: String Instead of Number

**Error**:
```json
{
  "type": "type_mismatch",
  "property": "limit",
  "message": "Expected number, got string",
  "expected": "number",
  "current": "100"
}
```

**Broken Configuration**:
```javascript
{
  "resource": "database",
  "operation": "select",
  "schema": {"__rl": true, "mode": "list", "value": "public"},
  "table": {"__rl": true, "mode": "list", "value": "users"},
  "returnAll": false,
  "limit": "100"  // ❌ String
}
```

**Fix**:
```javascript
{
  "resource": "database",
  "operation": "select",
  "schema": {"__rl": true, "mode": "list", "value": "public"},
  "table": {"__rl": true, "mode": "list", "value": "users"},
  "returnAll": false,
  "limit": 100  // ✅ Number
}
```

#### Example 2: Number Instead of String

**Error**:
```json
{
  "type": "invalid_configuration",
  "property": "channelId",
  "message": "Expected object but got number",
  "fix": "Ensure channelId follows the expected structure for resourceLocator type. Example: {\"mode\":\"id\",\"value\":\"abc123\"}"
}
```

**Broken Configuration**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": 12345,  // ❌ Number
  "messageType": "text",
  "text": "Hello!"
}
```

**Fix**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},  // ✅ Resource locator with a string value
  "messageType": "text",
  "text": "Hello!"
}
```

#### Example 3: Boolean as String

**Error**:
```json
{
  "type": "type_mismatch",
  "property": "sendHeaders",
  "message": "Expected boolean, got string",
  "expected": "boolean",
  "current": "true"
}
```

**Broken Configuration**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com",
  "sendHeaders": "true"  // ❌ String "true"
}
```

**Fix**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com",
  "sendHeaders": true  // ✅ Boolean true
}
```

#### Example 4: Object Instead of Array

**Error**:
```json
{
  "type": "type_mismatch",
  "property": "tags",
  "message": "Expected array, got object",
  "expected": "array",
  "current": {"tag": "important"}
}
```

**Broken Configuration**:
```javascript
{
  "name": "New Channel",
  "tags": {"tag": "important"}  // ❌ Object
}
```

**Fix**:
```javascript
{
  "name": "New Channel",
  "tags": ["important", "alerts"]  // ✅ Array
}
```

---

### 4. invalid_expression

**What it means**: n8n expression has syntax errors or invalid references

**When it occurs**:
- Missing `{{}}` around expressions
- Typos in variable names
- Referencing non-existent nodes or fields
- Invalid JavaScript syntax in expressions

**Moderately common**

**Related**: See **n8n Expression Syntax** skill for comprehensive expression guidance

> **Static validation catches expression *format*, not *resolution*.** `validate_workflow` / `n8n_validate_workflow` flag a missing `=` prefix (error) and a bare unwrapped `$json` reference (warning). Both skip this check for all LangChain nodes (`@n8n/n8n-nodes-langchain.*`, e.g. `text` and `systemMessage` of an AI Agent): check the `=` there yourself. `validate_node` flags neither: `"text": "{{ $json.name }}"` is `valid: true` there and is sent as literal text. Of the node names *inside* an expression only the form `$node["Name"].json` with double quotes is checked (error `Referenced node "Name" not found in workflow`). A typo in `$('Name')` or `$node['Name']` (Example 2 below) passes and fails only at *execution* time. A missing property (Examples 3 and 4 below) is never reported: the expression resolves to `null` or stays empty and the run stays green. Backtick template literals with `${...}` interpolation inside `{{ }}` are valid and are **not** flagged (n8n-mcp ≥ 2.63.0).

#### Example 1: Missing `=` Prefix

An expression field whose value contains `{{ }}` but doesn't start with `=` is treated as literal text — this is a real, static error.

**Error**:
```json
{
  "type": "error",
  "property": "assignments.assignments[0].value",
  "message": "Expression requires = prefix to be evaluated",
  "current": "{{ $json.name }}"
}
```

**Broken Configuration**:
```javascript
{
  "text": "{{ $json.name }}"  // ❌ Has braces but no leading =
}
```

**Fix**:
```javascript
{
  "text": "={{ $json.name }}"  // ✅ Leading = makes it an expression
}
```

> A *bare* reference with no braces at all — `"$json.name"` — is a **warning**, not an error ("possible unwrapped expression"); n8n treats it as literal text, so wrap it as `={{ $json.name }}` if you meant to evaluate it. `n8n_autofix_workflow` can add the missing `=` for you.

#### Example 2: Invalid Node Reference

**Error**:
```json
{
  "type": "invalid_expression",
  "property": "value",
  "message": "Referenced node 'HTTP Requets' does not exist",
  "current": "={{$node['HTTP Requets'].json.data}}"
}
```

**Broken Configuration**:
```javascript
{
  "field": "data",
  "value": "={{$node['HTTP Requets'].json.data}}"  // ❌ Typo in node name
}
```

**Fix**:
```javascript
{
  "field": "data",
  "value": "={{$node['HTTP Request'].json.data}}"  // ✅ Correct node name
}
```

#### Example 3: Invalid Property Access

**Symptom**: no expression error, neither in validation nor in the run; the field becomes `null` or stays empty.

**Broken Configuration**:
```javascript
{
  "text": "={{$json.data.user.name}}"  // ❌ Structure doesn't exist
}
```

**Fix** (with safe navigation):
```javascript
{
  "text": "={{$json.data?.user?.name || 'Unknown'}}"  // ✅ Safe navigation + fallback
}
```

#### Example 4: Webhook Data Access Error

**Symptom**: no expression error, neither in validation nor in the run; the field stays empty.

**Common Gotcha**: Webhook data is under `.body`!

**Broken Configuration**:
```javascript
{
  "field": "email",
  "value": "={{$json.email}}"  // ❌ Missing .body
}
```

**Fix**:
```javascript
{
  "field": "email",
  "value": "={{$json.body.email}}"  // ✅ Webhook data under .body
}
```

---

### 5. invalid_reference

**What it means**: Configuration references a node that doesn't exist in the workflow

**When it occurs**:
- Node was renamed or deleted
- Typo in node name
- Copy-pasting from another workflow

**Less common error**

> **Which of these validation actually catches**: a broken *connection* to a missing node (Example 2) is a hard error under every profile — `Connection to non-existent node: "X" from "Y"`. A node reference *inside an expression* (Examples 1 & 3, e.g. `$('Old Name')`) is **not** statically resolved — it fails at execution, not during validation. Only the form `$node["Old Name"]` with double quotes is reported. Fix expression references by hand or with the n8n Expression Syntax skill; fix connection references with `cleanStaleConnections`.

#### Example 1: Deleted Node Reference

**Error**:
```json
{
  "type": "invalid_reference",
  "property": "expression",
  "message": "Node 'Transform Data' does not exist in workflow",
  "referenced_node": "Transform Data"
}
```

**Broken Configuration**:
```javascript
{
  "value": "={{$node['Transform Data'].json.result}}"  // ❌ Node deleted
}
```

**Fix**:
```javascript
// Option 1: Update to existing node
{
  "value": "={{$node['Set'].json.result}}"
}

// Option 2: Remove expression if not needed
{
  "value": "default_value"
}
```

#### Example 2: Connection to Non-Existent Node

**Error**:
```json
{
  "type": "invalid_reference",
  "message": "Connection references node 'Slack1' which does not exist",
  "source": "HTTP Request",
  "target": "Slack1"
}
```

**Fix**: Use `cleanStaleConnections` operation:
```javascript
n8n_update_partial_workflow({
  id: "workflow-id",
  operations: [{
    type: "cleanStaleConnections"
  }]
})
```

#### Example 3: Renamed Node Not Updated

**Error**:
```json
{
  "type": "invalid_reference",
  "property": "expression",
  "message": "Node 'Get Weather' does not exist (did you mean 'Weather API'?)",
  "referenced_node": "Get Weather",
  "suggestions": ["Weather API"]
}
```

**Broken Configuration**:
```javascript
{
  "value": "={{$node['Get Weather'].json.temperature}}"  // ❌ Old name
}
```

**Fix**:
```javascript
{
  "value": "={{$node['Weather API'].json.temperature}}"  // ✅ Current name
}
```

---

## Warnings (Should Fix)

### 6. best_practice

**What it means**: Configuration works but doesn't follow best practices

**Severity**: Warning (doesn't block execution) — surfaces under `ai-friendly` / `strict` only (n8n-mcp ≥ 2.63.0). Error-handling *style* is never a hard error.

**When acceptable**: Development, testing, simple workflows

**When to fix**: Production workflows, critical operations

#### Example 1: Missing Error Handling

**Warning**:
```json
{
  "type": "best_practice",
  "property": "onError",
  "message": "Slack API can have rate limits and connection issues",
  "suggestion": "Add error handling: onError: 'continueRegularOutput'"
}
```

**Current Configuration**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "#alerts"},
  "messageType": "text",
  "text": "Alert!"
  // No error handling ⚠️
}
```

**Recommended Fix** (modern `onError`, set at node level):
```javascript
{
  "onError": "continueRegularOutput",  // prefer this over deprecated continueOnFail
  "retryOnFail": true,                 // maxTries defaults to 3 — stating it isn't required
  "parameters": {
    "resource": "message",
    "operation": "post",
    "select": "channel",
    "channelId": {"__rl": true, "mode": "name", "value": "#alerts"},
    "messageType": "text",
    "text": "Alert!"
  }
}
```

#### Example 2: No Retry Logic

**Warning**:
```json
{
  "type": "best_practice",
  "property": "retryOnFail",
  "message": "External API calls should retry on failure",
  "suggestion": "Add retryOnFail: true, maxTries: 3, waitBetweenTries: 1000"
}
```

**When to ignore**: Idempotent operations, APIs with their own retry logic

**When to fix**: Flaky external services, production automation. For a POST or another write, first make sure a repeat cannot create duplicates (idempotency key, upsert); see [FALSE_POSITIVES.md](FALSE_POSITIVES.md), section 2.

---

### 7. deprecated

**What it means**: Using a genuinely deprecated feature (e.g. `continueOnFail: true` — the validator suggests `onError: 'continueRegularOutput'` instead)

**Severity**: Warning (still works but may stop working in future) — surfaces under every profile

**When to fix**: Always (eventually)

#### Example 1: Outdated typeVersion (suggestion, not a deprecation)

Running an older-but-supported `typeVersion` is **normal, supported n8n behavior** — the vast majority of production workflows do. It is now a **suggestion** surfaced only under `ai-friendly` / `strict` (n8n-mcp ≥ 2.63.0), not a deprecation warning, and never an error. A `typeVersion` that *never existed* on a core node is still a hard error (it fails activation).

**Suggestion** (plain-string, `ai-friendly` / `strict`):
```
Outdated typeVersion for node "Slack": 1. Latest is 2.3.
```

**Fix** (optional — only if you want the newer node behavior):
```javascript
{
  "type": "n8n-nodes-base.slack",
  "typeVersion": 2.3,  // ✅ Updated — may need config changes for the new version
}
```

> `n8n_autofix_workflow` offers `typeversion-upgrade` (to latest, with migration) and `typeversion-correction` (downgrade an *unsupported* version to a real one).

---

### 8. performance

**What it means**: Configuration may cause performance issues

**Severity**: Warning

**When to fix**: High-volume workflows, large datasets

#### Example 1: Unbounded Query

**Warning**:
```json
{
  "type": "performance",
  "property": "query",
  "message": "SELECT without LIMIT can return massive datasets",
  "suggestion": "Add LIMIT clause or use pagination"
}
```

**Current**:
```sql
SELECT * FROM users WHERE active = true
```

**Fix**:
```sql
SELECT * FROM users WHERE active = true LIMIT 1000
```

---

## Auto-Sanitization Fixes

### 9. operator_structure

**What it means**: The exact shape of an IF/Switch/Filter condition (`singleValue`, `conditions.options` metadata)

**Severity**: Not a validation finding (n8n-mcp ≥ 2.63.0)

**Auto-Fix**: ✅ Only on nodes that an operation of `n8n_update_partial_workflow` touches (`addNode`, `updateNode`, `patchNodeField`). `n8n_create_workflow` stores nodes as given, and updates to other nodes leave a node as it is.

Validation **accepts** a condition whether or not `singleValue` and the `conditions.options` sub-fields are present. The run is stricter: without `singleValue` and with `rightValue: ""` a unary operator of type boolean, number, dateTime, array or object fails under strict validation ("Wrong type: '' is a string but was expecting a boolean", run on n8n 2.50.6 with IF 2.2). The sanitizer still tidies these into the canonical form on touched nodes, but write them explicitly, because it does not run on create or on untouched nodes. The before/after below is what the sanitizer produces, **not** something the validator errors on.

**Still real errors** (these are *not* auto-fixed — they change behavior): a legacy or made-up operator name (e.g. `smaller`, `isEmpty`, `greaterThan`; the current names are `lt`, `empty`, `gt`) inside a v2 structure (`"Operation 'smaller' is not valid for type 'string'"`), a v1-shaped `conditions` object on a v2 node (silently evaluates true), and a filter object without the inner `conditions` array. An empty array (`conditions: []`) is **not** reported: with `combinator: "and"` every item takes the true branch, with `"or"` the false branch.

#### Normalized on Save: Binary Operators

**Before** (you send this in `addNode` or `updateNode`):
```javascript
{
  "type": "boolean",
  "operation": "equals",
  "singleValue": true  // ❌ Wrong for binary operator
}
```

**After** (auto-sanitization fixes it):
```javascript
{
  "type": "boolean",
  "operation": "equals"
  // singleValue removed ✅
}
```

On a node sent with `n8n_create_workflow` this is **not** corrected: leave `singleValue` out yourself.

#### Normalized on Save: Unary Operators

**Before**:
```javascript
{
  "type": "boolean",
  "operation": "empty"
  // Missing singleValue ❌
}
```

**After**:
```javascript
{
  "type": "boolean",
  "operation": "empty",
  "singleValue": true  // ✅ Added automatically
}
```

**What you should do**: Write `"singleValue": true` explicitly on every unary operator. At run time only string operators work without it, and only touched nodes get it added.

---

## patchNodeField Errors

**What it means**: A `patchNodeField` operation failed during `n8n_update_partial_workflow`

The `patchNodeField` operation is strict by design — it errors instead of silently continuing when something is wrong. This catches mistakes early but means you need to handle these specific error cases.

### Error: Find string not found

The patch's `find` value doesn't exist in the target field. This usually means the content was already changed, or the find string has a typo.

```
patchNodeField: find string not found in field "parameters.jsCode"
```

**How to fix**: Double-check the exact string. Use `n8n_get_workflow` to inspect the current field value. Whitespace and line endings matter — if unsure, use `regex: true` with `\s+` for flexible whitespace matching.

### Error: Ambiguous match (multiple occurrences)

The find string appears more than once in the field. Without `replaceAll: true`, this is treated as ambiguous and rejected.

```
patchNodeField: find string matches 3 times in field "parameters.jsCode" — set replaceAll: true to replace all, or use a more specific find string
```

**How to fix**: Either set `replaceAll: true` if you want to replace all occurrences, or make your find string more specific to match only the intended location.

### Error: Invalid regex pattern

When `regex: true`, the pattern is validated for correctness and safety.

```
patchNodeField: invalid or unsafe regex pattern
```

**How to fix**: Check regex syntax. Nested quantifiers like `(a+)+` and overlapping alternations like `(\w|\d)+` are rejected as ReDoS risks. Simplify the pattern.

---

## Auto-Sanitization: What It CANNOT Fix

Auto-sanitization handles operator structure (binary/unary `singleValue`, IF/Switch metadata) automatically on nodes touched by `n8n_update_partial_workflow`. It does **not** fix these — you must handle them manually:

### Broken Connections

References to non-existent nodes.

**Solution**: Use the `cleanStaleConnections` operation in `n8n_update_partial_workflow`.

### Branch Count Mismatches

3 Switch rules but only 2 output connections.

**Solution**: Add missing connections or remove extra rules.

### Paradoxical Corrupt States

API returns corrupt data but rejects updates.

**Solution**: Create a new workflow and move the nodes over. Never change the database by hand.

---

## Recovery Patterns

### Pattern 1: Progressive Validation

**Problem**: Too many errors at once

**Solution**:
```javascript
// Step 1: Required fields plus every field that steers the behaviour
let config = {
  resource: "message",
  operation: "post",
  select: "channel",
  channelId: {__rl: true, mode: "name", value: "#general"},
  messageType: "text",
  text: "Hello"
};

validate_node({nodeType: "nodes-base.slack", config, profile: "runtime"});
// ✅ Valid

// Step 2: Add features one by one
config.otherOptions = {includeLinkToWorkflow: false};
validate_node({nodeType: "nodes-base.slack", config, profile: "runtime"});

config.messageType = "block";
config.blocksUi = '={{ { "blocks": [{ "type": "divider" }] } }}';  // text stays as the notification fallback
validate_node({nodeType: "nodes-base.slack", config, profile: "runtime"});
```

### Pattern 2: Error Triage

**Problem**: Multiple errors

**Solution**:
```javascript
const result = validate_node({...});

// 1. Fix errors (must fix)
result.errors.forEach(error => {
  console.log(`MUST FIX: ${error.property} - ${error.message}`);
});

// 2. Review warnings (should fix)
result.warnings.forEach(warning => {
  console.log(`SHOULD FIX: ${warning.property} - ${warning.message}`);
});

// 3. Consider suggestions (optional)
result.suggestions.forEach(sug => {
  console.log(`OPTIONAL: ${sug.message}`);
});
```

### Pattern 3: Use get_node

**Problem**: Don't know what's required

**Solution**:
```javascript
// Before configuring, check requirements
const info = get_node({
  nodeType: "nodes-base.slack"
});

// Look for required fields
info.properties.forEach(prop => {
  if (prop.required) {
    console.log(`Required: ${prop.name} (${prop.type})`);
  }
});
```

---

## Summary

**Most Common Errors**:
1. `missing_required` - Always check get_node
2. `invalid_value` - Check allowed values
3. `type_mismatch` - Use correct data types
4. `invalid_expression` - Use Expression Syntax skill
5. `invalid_reference` - Clean stale connections

**Auto-Fixed**:
- `operator_structure` - only on nodes touched by `n8n_update_partial_workflow`; write the canonical form yourself on create

**Related Skills**:
- **[SKILL.md](SKILL.md)** - Main validation guide
- **[FALSE_POSITIVES.md](FALSE_POSITIVES.md)** - When to ignore warnings
- **n8n Expression Syntax** - Fix expression errors
- **n8n MCP Tools Expert** - Use validation tools correctly
