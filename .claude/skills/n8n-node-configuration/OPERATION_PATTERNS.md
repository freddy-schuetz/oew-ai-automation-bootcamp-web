# Operation Patterns Guide

Common node configuration patterns organized by node type and operation.

---

## Overview

**Purpose**: Quick reference for common node configurations

**Coverage**: Frequently used nodes

**Pattern format**:
- Minimal: the required fields only (then set every parameter that steers the behaviour explicitly)
- Common options
- Real-world examples
- Gotchas and tips

---

## HTTP & API Nodes

### HTTP Request (nodes-base.httpRequest)

Most versatile node for HTTP operations

#### GET Request

**Minimal**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com/users",
  "authentication": "none"
}
```

**With query parameters**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com/users",
  "authentication": "none",
  "sendQuery": true,
  "queryParameters": {
    "parameters": [
      {
        "name": "limit",
        "value": "100"
      },
      {
        "name": "offset",
        "value": "={{$json.offset}}"
      }
    ]
  }
}
```

**With authentication**:
```javascript
{
  "method": "GET",
  "url": "https://api.example.com/users",
  "authentication": "genericCredentialType",
  "genericAuthType": "httpHeaderAuth"
}
```

#### POST with JSON

**Minimal**:
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/users",
  "authentication": "none",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: 'John Doe', email: 'john@example.com' } }}"
}
```

**With expressions**:
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/users",
  "authentication": "none",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: $json.name, email: $json.email, metadata: { source: 'n8n', timestamp: $now.toISO() } } }}"
}
```

**Gotcha**: Remember `sendBody: true` for POST/PUT/PATCH, and put the JSON into `jsonBody`! A `body: {...}` object validates, but the request goes out with an empty body.

#### PUT/PATCH Request

**Pattern**: Same as POST, but method changes
```javascript
{
  "method": "PUT",  // or "PATCH"
  "url": "https://api.example.com/users/123",
  "authentication": "none",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: 'Updated Name' } }}"
}
```

#### DELETE Request

**Minimal** (no body):
```javascript
{
  "method": "DELETE",
  "url": "https://api.example.com/users/123",
  "authentication": "none"
}
```

**With body** (some APIs allow):
```javascript
{
  "method": "DELETE",
  "url": "https://api.example.com/users",
  "authentication": "none",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { ids: ['123', '456'] } }}"
}
```

---

### Webhook (nodes-base.webhook)

#### Basic Webhook

**Minimal**:
```javascript
{
  "path": "my-webhook",
  "httpMethod": "POST",
  "responseMode": "onReceived"
}
```

**Gotcha**: Webhook data is under `$json.body`, not `$json`! Query parameters arrive in `$json.query`.

```javascript
// ❌ Wrong
{
  "text": "={{$json.email}}"
}

// ✅ Correct
{
  "text": "={{$json.body.email}}"
}
```

#### Webhook with Authentication

**Header auth**:
```javascript
{
  "path": "secure-webhook",
  "httpMethod": "POST",
  "responseMode": "onReceived",
  "authentication": "headerAuth",
  "options": {
    "responseCode": { "values": { "responseCode": 200 } },
    "responseData": "{\n  \"success\": true\n}"
  }
}
```

#### Webhook Returning Data

**Custom response**:
```javascript
{
  "path": "my-webhook",
  "httpMethod": "POST",
  "responseMode": "lastNode",  // Return data from last node
  "options": {
    "responseCode": { "values": { "responseCode": 201 } },
    "responseHeaders": {
      "entries": [
        {
          "name": "Content-Type",
          "value": "application/json"
        }
      ]
    }
  }
}
```

---

## Communication Nodes

### Slack (nodes-base.slack)

#### Post Message

**Minimal**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},
  "messageType": "text",
  "text": "Hello from n8n!"
}
```

**With dynamic content**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "={{ $json.channel }}"},
  "messageType": "text",
  "text": "=New user: {{ $json.name }} ({{ $json.email }})"
}
```

**With attachments**:
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "#alerts"},
  "messageType": "attachment",  // Shows attachments, hides text
  "attachments": [
    {
      "fallback": "Error Alert",
      "color": "#ff0000",
      "fields": {
        "item": [
          {
            "title": "Error Type",
            "value": "={{ $json.errorType }}"
          },
          {
            "title": "Timestamp",
            "value": "={{ $now.toLocaleString() }}"
          }
        ]
      }
    }
  ]
}
```

**Gotcha**: The channel goes into `channelId`: `mode: "name"` with a leading `#`, or `mode: "id"` with the channel ID! The old field `channel` is gone. Slack calls attachments a legacy feature; for new messages prefer blocks (`messageType: "block"`, `blocksUi`, see [NODE_FAMILY_GOTCHAS.md](NODE_FAMILY_GOTCHAS.md#slack)).

#### Update Message

**Minimal**:
```javascript
{
  "resource": "message",
  "operation": "update",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},
  "ts": "1700000000.000100",  // From previous message post
  "messageType": "text",
  "text": "Updated message content"
}
```

**Note**: `ts` and `channelId` are both required; a missing `channelId` is reported under the old name `channel` ("Channel is required to update a message"): set `channelId`, not `channel`

#### Create Channel

**Minimal**:
```javascript
{
  "resource": "channel",
  "operation": "create",
  "channelId": "new-project-channel",  // The new name as a plain string. Lowercase, no spaces
  "channelVisibility": "public"        // or "private"
}
```

**Gotcha**: Channel name must be lowercase, no spaces, 1-80 chars! `validate_node` reports a missing `name` here, although the node's field is `channelId` (see `visibleProperties`).

---

### Gmail (nodes-base.gmail)

#### Send Email

**Minimal**:
```javascript
{
  "resource": "message",
  "operation": "send",
  "sendTo": "user@example.com",
  "subject": "Hello from n8n",
  "emailType": "text",  // or "html"
  "message": "This is the email body"
}
```

**With dynamic content**:
```javascript
{
  "resource": "message",
  "operation": "send",
  "sendTo": "={{$json.email}}",
  "subject": "=Order Confirmation #{{$json.orderId}}",
  "emailType": "text",
  "message": "=Dear {{$json.name}},\n\nYour order has been confirmed.\n\nThank you!",
  "options": {
    "ccList": "admin@example.com",
    "replyTo": "support@example.com"
  }
}
```

**Gotcha**: The recipient field is `sendTo`, not `to`. A field that contains `{{ }}` needs a leading `=`, otherwise the braces are sent as plain text.

#### Get Email

**Minimal**:
```javascript
{
  "resource": "message",
  "operation": "getAll",
  "returnAll": false,
  "limit": 10
}
```

**With filters**:
```javascript
{
  "resource": "message",
  "operation": "getAll",
  "returnAll": false,
  "limit": 50,
  "filters": {
    "q": "is:unread from:important@example.com",
    "labelIds": ["INBOX"]
  }
}
```

---

## Database Nodes

### Postgres (nodes-base.postgres)

Database operations

#### Execute Query

**Minimal** (SELECT):
```javascript
{
  "resource": "database",
  "operation": "executeQuery",
  "query": "SELECT * FROM users WHERE active = true LIMIT 100"
}
```

**With parameters** (SQL injection prevention):
```javascript
{
  "resource": "database",
  "operation": "executeQuery",
  "query": "SELECT * FROM users WHERE email = $1 AND active = $2",
  "options": {
    "queryReplacement": "={{ [$json.email, true] }}"  // $1, $2 in this order
  }
}
```

**Gotcha**: ALWAYS use parameterized queries for user input! The values go into `options.queryReplacement`, as an array expression or a comma-separated list. The current node has no `parameters` and no `additionalFields.queryParameters`: with those, `$1` gets no value.

```javascript
// ❌ BAD - SQL injection risk!
{
  "query": "=SELECT * FROM users WHERE email = '{{$json.email}}'"
}

// ✅ GOOD - Parameterized
{
  "query": "SELECT * FROM users WHERE email = $1",
  "options": {
    "queryReplacement": "={{ [$json.email] }}"
  }
}
```

#### Insert

**Minimal**:
```javascript
{
  "resource": "database",
  "operation": "insert",
  "schema": {"__rl": true, "mode": "list", "value": "public"},
  "table": {"__rl": true, "mode": "name", "value": "users"},
  "columns": {
    "mappingMode": "defineBelow",  // or "autoMapInputData"
    "value": {
      "name": "John Doe",
      "email": "john@example.com",
      "created_at": "={{ $now.toISO() }}"
    },
    "matchingColumns": [],
    "schema": []
  },
  "options": {}
}
```

**With expressions**:
```javascript
{
  "resource": "database",
  "operation": "insert",
  "schema": {"__rl": true, "mode": "list", "value": "public"},
  "table": {"__rl": true, "mode": "name", "value": "users"},
  "columns": {
    "mappingMode": "defineBelow",
    "value": {
      "name": "={{ $json.name }}",
      "email": "={{ $json.email }}",
      "metadata": "={{ JSON.stringify($json) }}"
    },
    "matchingColumns": [],
    "schema": []
  },
  "options": {}
}
```

**Gotcha**: `schema` and `table` are resource locators, `columns` is a resourceMapper. A plain string such as `"columns": "name,email"` is the form of an older node version.

#### Update

**Minimal**:
```javascript
{
  "resource": "database",
  "operation": "update",
  "schema": {"__rl": true, "mode": "list", "value": "public"},
  "table": {"__rl": true, "mode": "name", "value": "users"},
  "columns": {
    "mappingMode": "defineBelow",
    "value": {
      "id": "={{ $json.id }}",
      "name": "Updated Name",
      "email": "newemail@example.com"
    },
    "matchingColumns": ["id"],  // finds the row to update
    "schema": []
  },
  "options": {}
}
```

---

## Storage Nodes

### Data Table (nodes-base.dataTable)

Persistent, structured per-project key-value storage — an in-n8n alternative to external SQL for small state like buffers, de-dup sets, counters, or lookup caches. **Do not confuse with the MCP tool `n8n_manage_datatable`** — that tool manages tables from outside n8n (create/list/delete tables and rows from Claude). The **`nodes-base.dataTable` node** below is what you drop *into a workflow* to read/write rows during execution.

> **Verified end-to-end against live n8n on 2026-04-08** with a 15-node assertion harness exercising every claim below: insert returning rows with system `id`, `like` operator, `returnAll`, `allConditions` AND-of-multiple-filters, `isTrue` unary boolean condition, `upsert` with `matchingColumns` (no duplicates), `defineBelow` resourceMapper writing values, `deleteRows` (the reserved-word workaround) returning affected rows, and `dataTableId` resourceLocator in `mode: "name"`. All 6 assertions passed.

**Node shape**:
- `type`: `n8n-nodes-base.dataTable`
- `typeVersion`: `1.1` (also `1`)
- `resource`: `"row"` or `"table"`
- Row `operation` values — note the reserved-word workaround on delete:
  - `"insert"` — Insert row
  - `"get"` — Get row(s)
  - `"update"` — Update row(s) matching conditions
  - `"upsert"` — Update if match, else insert
  - `"deleteRows"` — Delete row(s) matching conditions (**not `"delete"`** — `delete` is a JS reserved word, the node uses `deleteRows`)
  - `"rowExists"` — Pass through input if at least one match
  - `"rowNotExists"` — Pass through input if zero matches

**Table selection** — always a resourceLocator parameter named `dataTableId`:
```javascript
"dataTableId": {
  "__rl": true,
  "mode": "list",      // or "name" or "id"
  "value": "dt_xyz123" // or the name when mode=name
}
```

**Row mapping** (insert/update/upsert) — resourceMapper parameter named `columns`:
```javascript
"columns": {
  "mappingMode": "defineBelow",    // or "autoMapInputData"
  "value": {
    "user_email": "={{ $json.email }}",
    "score": "={{ $json.score }}",
    "active": true
  },
  "matchingColumns": [],           // filled for update/upsert match keys
  "schema": [],                    // n8n re-loads at runtime; safe to leave empty
  "attemptToConvertTypes": false,
  "convertFieldsToString": false
}
```
In `autoMapInputData` mode, incoming item field names must match column names exactly and `value` is ignored.

**Filtering** (get/update/upsert/deleteRows/rowExists/rowNotExists):
```javascript
"matchType": "anyCondition",   // or "allConditions"
"filters": {
  "conditions": [
    { "keyName": "user_email", "condition": "eq",        "keyValue": "a@b.com" },
    { "keyName": "score",      "condition": "gte",       "keyValue": 10 },
    { "keyName": "archived",   "condition": "isNotEmpty"  }
  ]
}
```
Supported `condition` values: `eq, neq, like, ilike, gt, gte, lt, lte, isEmpty, isNotEmpty, isTrue, isFalse`. The last four are unary — omit `keyValue`.

**Get options**: `returnAll: true` bypasses the default 50-row limit. Ordering uses the top-level fields `orderBy: true`, `orderByColumn` and `orderByDirection` (`ASC` or `DESC`), not `options`.

**Insert option**: `options.optimizeBulk: true` skips returning inserted rows for ~5x bulk throughput. Do not use when downstream nodes need the inserted row ids.

**Mutating ops** (update/upsert/deleteRows) accept `options.dryRun: true` — returns the rows that *would* be affected with before/after states, without writing.

#### Minimal Insert
```javascript
{
  "resource": "row",
  "operation": "insert",
  "dataTableId": { "__rl": true, "mode": "name", "value": "email_buffer" },
  "columns": {
    "mappingMode": "defineBelow",
    "value": {
      "from_name": "={{ $json.from_name }}",
      "subject":   "={{ $json.subject }}"
    },
    "matchingColumns": [],
    "schema": []
  },
  "options": {}
}
```

#### Get All Rows
`Get` also works without conditions: with `returnAll: true` it returns every row. The filter on the always-populated system `id` column below gives the same result and is optional here; `deleteRows`, `update` and `upsert` do need a condition.
```javascript
{
  "resource": "row",
  "operation": "get",
  "dataTableId": { "__rl": true, "mode": "name", "value": "email_buffer" },
  "matchType": "anyCondition",
  "filters": {
    "conditions": [ { "keyName": "id", "condition": "isNotEmpty" } ]
  },
  "returnAll": true,
  "options": {}
}
```

#### Delete All Rows
Same `id isNotEmpty` trick — a delete without conditions throws `At least one condition is required`.
```javascript
{
  "resource": "row",
  "operation": "deleteRows",
  "dataTableId": { "__rl": true, "mode": "name", "value": "email_buffer" },
  "matchType": "anyCondition",
  "filters": {
    "conditions": [ { "keyName": "id", "condition": "isNotEmpty" } ]
  },
  "options": {}
}
```

#### Upsert by Natural Key
```javascript
{
  "resource": "row",
  "operation": "upsert",
  "dataTableId": { "__rl": true, "mode": "name", "value": "user_scores" },
  "matchType": "allConditions",
  "filters": {
    "conditions": [ { "keyName": "user_email", "condition": "eq", "keyValue": "={{ $json.email }}" } ]
  },
  "columns": {
    "mappingMode": "defineBelow",
    "value": {
      "user_email": "={{ $json.email }}",
      "score":      "={{ $json.score }}"
    },
    "matchingColumns": ["user_email"],
    "schema": []
  },
  "options": {}
}
```

**System columns**: every table auto-has `id` plus created/updated timestamps — you don't declare these and can't write to them. They're usable in filters.

**When to reach for Data Table vs alternatives**:

| Need | Use |
|------|-----|
| Small per-workflow scratch state, single workflow, not durable across workflow edits | `$getWorkflowStaticData('global')` inside a Code node |
| Persistent structured state, queryable by column, survives workflow rename/edit/deactivation, shared across multiple workflows in the same project | **Data Table node** |
| Large datasets (>>10k rows), complex joins, transactions, FKs, indexes | External Postgres/MySQL |
| Unstructured key-value cache with TTL | Redis |

**Gotchas**:
- Scope is **per project** — Data Tables are not shared across n8n projects. Move a workflow to another project and its Data Table references break.
- Filter operator `eq` on a column that doesn't exist in the table returns a validation error at execution, not at import — always verify column names match the live table.
- Expression values in `columns.value` are evaluated per input item. Insert still writes all input items in one bulk call, with or without `optimizeBulk` (only an expression in `dataTableId` forces one call per item); `optimizeBulk` only stops it from returning the inserted rows.
- `deleteRows` is the operation value, not `delete`. Using `delete` will import but fail at execution with "unknown operation".
- Race condition in buffer/flush patterns: rows added between `Get` and `deleteRows` will be wiped without being read. For at-least-once semantics, delete by specific row ids returned from `Get` instead of by a broad filter.
- **Zero-match halts the chain.** When `get`, `deleteRows` or `update` matches 0 rows, the node emits 0 output items (`upsert` inserts and returns the row) and n8n stops the downstream branch silently — no error, just nothing happens. This bites cleanup steps in idempotent test/setup workflows where the table starts empty. Fix: set node-level `"alwaysOutputData": true` (sibling of `parameters`/`type`, NOT inside `parameters`) on any DT node that may legitimately match nothing. The node will then emit a single empty item and the chain continues.
- **DT operations other than `insert` execute once per input item.** A `Get` node fed 3 input items will run 3 separate queries and concatenate the results — usually not what you want. Set the node-level `"executeOnce": true` (sibling of `parameters`) on a DT op that should run exactly once; it runs on the first input item only. No "collapse" Code node is needed.

---

## Data Transformation Nodes

### Set (nodes-base.set)

#### Set Fixed Values

**Minimal**:
```javascript
{
  "mode": "manual",
  "duplicateItem": false,
  "includeOtherFields": true,   // keep the item's other fields and its file
  "assignments": {
    "assignments": [
      {
        "name": "status",
        "value": "active",
        "type": "string"
      },
      {
        "name": "count",
        "value": 100,
        "type": "number"
      }
    ]
  }
}
```

#### Set from Input Data

**Mapping data**:
```javascript
{
  "mode": "manual",
  "duplicateItem": false,
  "includeOtherFields": false,  // output only the fields below
  "assignments": {
    "assignments": [
      {
        "name": "fullName",
        "value": "={{$json.firstName}} {{$json.lastName}}",
        "type": "string"
      },
      {
        "name": "email",
        "value": "={{$json.email.toLowerCase()}}",
        "type": "string"
      },
      {
        "name": "timestamp",
        "value": "={{$now.toISO()}}",
        "type": "string"
      }
    ]
  }
}
```

**Gotcha**: Without `"includeOtherFields": true` the output holds only the assigned fields; all other input fields and the binary data are dropped. Set it explicitly (`true` or `false`).

**Gotcha**: Use correct `type` for each field!

```javascript
// ❌ Wrong type
{
  "name": "age",
  "value": "25",      // String
  "type": "string"    // Will be string "25"
}

// ✅ Correct type
{
  "name": "age",
  "value": 25,        // Number
  "type": "number"    // Will be number 25
}
```

---

### Code (nodes-base.code)

JavaScript execution

> The two examples below only show the Code node's config shape. Both jobs are Edit Fields expressions in a real
> workflow (`{{ $json.name.toUpperCase() }}`). A new Code node has to pass the gate in `n8n-code-javascript` and carries
> `"notes": "Why Code: <native node considered> — <reason>"`. Native transform configs: [NATIVE_NODES.md](NATIVE_NODES.md).

#### Simple Transformation

**Minimal**:
```javascript
{
  "mode": "runOnceForAllItems",
  "jsCode": "return $input.all().map(item => ({\n  json: {\n    name: item.json.name.toUpperCase(),\n    email: item.json.email\n  }\n}));"
}
```

**Per-item processing**:
```javascript
{
  "mode": "runOnceForEachItem",
  "jsCode": "// Process each item\nconst data = $input.item.json;\n\nreturn {\n  json: {\n    fullName: `${data.firstName} ${data.lastName}`,\n    email: data.email.toLowerCase(),\n    timestamp: new Date().toISOString()\n  }\n};"
}
```

**Gotcha**: In Code nodes, use `$input.item.json` (Run Once for Each Item) or `$input.all()` (Run Once for All Items), NOT `{{...}}`!

```javascript
// ❌ Wrong - expressions don't work in Code nodes
{
  "jsCode": "const name = '={{$json.name}}';"
}

// ✅ Correct - direct access
{
  "jsCode": "const name = $input.item.json.name;"
}
```

---

## Conditional Nodes

### IF (nodes-base.if)

Conditional logic (examples for typeVersion 2.2; set `conditions.options.version` to `3` on 2.3 and to `4` on 2.4)

#### String Comparison

**Equals** (binary):
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.status }}",
        "rightValue": "active",
        "operator": {"type": "string", "operation": "equals"}
      }
    ]
  }
}
```

**Contains** (binary):
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.email }}",
        "rightValue": "@example.com",
        "operator": {"type": "string", "operation": "contains"}
      }
    ]
  }
}
```

**Empty** (unary):
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.email }}",
        "rightValue": "",  // Not used - unary operator
        "operator": {"type": "string", "operation": "empty", "singleValue": true}
      }
    ]
  }
}
```

**Gotcha**: Unary operators (empty, notEmpty) don't need a rightValue, but `"singleValue": true` in `operator`! The old form `conditions.string[{value1, operation, value2}]` is not evaluated by IF v2: the node always takes the true branch.

**Gotcha**: With `onError: "continueErrorOutput"` or `"continueRegularOutput"`, items whose evaluation fails (for example a number where strict validation expects a string) go silently to the false branch, and the error output stays empty. Do not rely on an error output at an IF: fix the type or set `conditions.options.typeValidation: "loose"` (the top-level `looseTypeValidation: true` is only the editor's switch and changes nothing at run time on its own).

#### Number Comparison

**Greater than**:
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.age }}",
        "rightValue": 18,
        "operator": {"type": "number", "operation": "gt"}
      }
    ]
  }
}
```

#### Boolean Comparison

**Is true**:
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.isActive }}",
        "rightValue": "",  // Not used - unary operator
        "operator": {"type": "boolean", "operation": "true", "singleValue": true}
      }
    ]
  }
}
```

#### Multiple Conditions (AND)

**All must match**:
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",  // AND logic
    "conditions": [
      {
        "leftValue": "={{ $json.status }}",
        "rightValue": "active",
        "operator": {"type": "string", "operation": "equals"}
      },
      {
        "leftValue": "={{ $json.age }}",
        "rightValue": 18,
        "operator": {"type": "number", "operation": "gt"}
      }
    ]
  }
}
```

#### Multiple Conditions (OR)

**Any can match**:
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "or",  // OR logic
    "conditions": [
      {
        "leftValue": "={{ $json.status }}",
        "rightValue": "active",
        "operator": {"type": "string", "operation": "equals"}
      },
      {
        "leftValue": "={{ $json.status }}",
        "rightValue": "pending",
        "operator": {"type": "string", "operation": "equals"}
      }
    ]
  }
}
```

---

### Switch (nodes-base.switch)

Multi-way routing

#### Basic Switch

**Minimal**:
```javascript
{
  "mode": "rules",
  "rules": {
    "values": [
      {
        "conditions": {
          "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
          "combinator": "and",
          "conditions": [
            {
              "leftValue": "={{ $json.status }}",
              "rightValue": "active",
              "operator": {"type": "string", "operation": "equals"}
            }
          ]
        },
        "renameOutput": true,
        "outputKey": "Active"
      },
      {
        "conditions": {
          "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
          "combinator": "and",
          "conditions": [
            {
              "leftValue": "={{ $json.status }}",
              "rightValue": "pending",
              "operator": {"type": "string", "operation": "equals"}
            }
          ]
        },
        "renameOutput": true,
        "outputKey": "Pending"
      }
    ]
  },
  "options": {
    "fallbackOutput": "extra",  // Catch-all for non-matching
    "renameFallbackOutput": "Unexpected"
  }
}
```

**Gotcha**: Each rule creates one output, the fallback adds one more. Wire all of them!

---

## AI Nodes

### OpenAI (nodes-langchain.openAi)

AI operations

#### Chat Completion

**Minimal**:
```javascript
{
  "resource": "text",
  "operation": "response",  // "Message a Model"
  "modelId": {"__rl": true, "mode": "id", "value": "<model-id>"},
  "responses": {
    "values": [
      {
        "type": "text",
        "role": "user",
        "content": "={{$json.prompt}}"
      }
    ]
  },
  "simplify": true,
  "options": {}
}
```

**With system prompt**:
```javascript
{
  "resource": "text",
  "operation": "response",
  "modelId": {"__rl": true, "mode": "id", "value": "<model-id>"},
  "responses": {
    "values": [
      {
        "type": "text",
        "role": "system",
        "content": "You are a helpful assistant specialized in customer support."
      },
      {
        "type": "text",
        "role": "user",
        "content": "={{$json.userMessage}}"
      }
    ]
  },
  "simplify": true,
  "options": {
    "temperature": 0.7,  // not accepted by every model
    "maxTokens": 500
  }
}
```

**Gotcha**: These examples are for typeVersion 2.x. `validate_node` does not report a missing `modelId` or empty `responses`. Take exact model IDs from the node's model list or the provider's documentation, not from this file.

---

## Schedule Nodes

### Schedule Trigger (nodes-base.scheduleTrigger)

Time-based workflows

#### Daily at Specific Time

**Minimal**:
```javascript
{
  "rule": {
    "interval": [
      {
        "field": "days",
        "daysInterval": 1,
        "triggerAtHour": 9,
        "triggerAtMinute": 0
      }
    ]
  }
}
```

**Gotcha**: Always set the timezone explicitly, in the workflow settings! The node itself has no timezone field.

```javascript
// ❌ Bad - rule.timezone does not exist and is ignored
{
  "rule": {
    "interval": [...],
    "timezone": "Europe/Berlin"
  }
}

// ✅ Good - timezone in the workflow settings
n8n_update_partial_workflow({
  id: "workflow-id",
  intent: "Set the workflow timezone",
  operations: [{type: "updateSettings", settings: {timezone: "Europe/Berlin"}}]
})
```

Without a workflow timezone the instance default applies; if `GENERIC_TIMEZONE` is not set either, that is America/New_York, not the host's clock.

**Gotcha**: `mode`, `unit`, `hour` and `rule.timezone` do not exist. `validate_node` still says valid, and the trigger then runs on its default schedule.

#### Every N Minutes

**Minimal**:
```javascript
{
  "rule": {
    "interval": [
      {
        "field": "minutes",
        "minutesInterval": 15
      }
    ]
  }
}
```

#### Cron Expression

**Advanced scheduling**:
```javascript
{
  "rule": {
    "interval": [
      {
        "field": "cronExpression",
        "expression": "0 */2 * * *"  // Every 2 hours
      }
    ]
  }
}
```

---

## Summary

**Key Patterns by Category**:

| Category | Most Common | Key Gotcha |
|---|---|---|
| HTTP/API | GET, POST JSON | Remember sendBody: true + jsonBody |
| Webhooks | POST receiver | Data under $json.body |
| Communication | Slack post | `select` + `channelId` (resource locator) |
| Database | SELECT with params | Use parameterized queries (`options.queryReplacement`) |
| Transform | Set assignments | Correct type per field |
| Conditional | IF string equals | Unary vs binary operators |
| AI | OpenAI message a model | System + user messages in `responses` |
| Schedule | Daily at time | Set timezone explicitly in the workflow settings |

**Configuration Approach**:
1. Use patterns as starting point
2. Adapt to your use case and set every parameter that steers the behaviour
3. Validate configuration (`profile: "runtime"`)
4. Iterate based on errors
5. Deploy when valid, then test before activation

**Related Files**:
- **[SKILL.md](SKILL.md)** - Configuration workflow and philosophy
- **[DEPENDENCIES.md](DEPENDENCIES.md)** - Property dependency rules

---

## Worked Example: Configuring HTTP Request Step by Step

A full walkthrough of building a `POST` JSON request: start with the required fields, then use `visibleProperties` to find the body fields, because validation reports no error for a missing body.

**Step 1**: Identify what you need
```javascript
// Goal: POST JSON to API
```

**Step 2**: Get node info
```javascript
const info = get_node({
  nodeType: "nodes-base.httpRequest"
});

// Returns: method, url, authentication, sendBody and the body fields that follow from it
```

**Step 3**: Required fields first
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/create",
  "authentication": "none"
}
```

**Step 4**: Validate
```javascript
validate_node({
  nodeType: "nodes-base.httpRequest",
  config,
  profile: "runtime"
});
// → valid: true, but this POST has no body
// → visibleProperties: ..., sendBody, ...
```

**Step 5**: Switch the body on
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/create",
  "authentication": "none",
  "sendBody": true
}
```

**Step 6**: Validate again
```javascript
validate_node({nodeType: "nodes-base.httpRequest", config, profile: "runtime"});
// → valid: true, the body is still empty
// → visibleProperties now also lists contentType, specifyBody, bodyParameters
```

**Step 7**: Complete configuration
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/create",
  "authentication": "none",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: $json.name, email: $json.email } }}"
}
```

**Step 8**: Final validation
```javascript
validate_node({nodeType: "nodes-base.httpRequest", config, profile: "runtime"});
// → Valid, and jsonBody appears in visibleProperties ✅
```

---

## Operation-Specific Configuration Examples

Concrete configs showing how required fields differ by resource + operation.

### Slack Node Examples

#### Post Message
```javascript
{
  "resource": "message",
  "operation": "post",
  "select": "channel",        // Required
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},  // Required
  "messageType": "text",      // "block" shows blocksUi, "attachment" shows attachments
  "text": "Hello!"            // Required
}
```

#### Update Message
```javascript
{
  "resource": "message",
  "operation": "update",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},  // Required
  "ts": "1700000000.000100",  // Required (different from post!)
  "messageType": "text",
  "text": "Updated!"          // Required
}
```

#### Create Channel
```javascript
{
  "resource": "channel",
  "operation": "create",
  "channelId": "new-channel",     // Required (plain string: the new name)
  "channelVisibility": "public"   // or "private"
  // Note: text NOT required for this operation
}
```

### HTTP Request Node Examples

#### GET Request
```javascript
{
  "method": "GET",
  "url": "https://api.example.com/users",
  "authentication": "genericCredentialType",
  "genericAuthType": "httpHeaderAuth",
  "sendQuery": true,                    // Optional
  "queryParameters": {                  // Shows when sendQuery=true
    "parameters": [
      {
        "name": "limit",
        "value": "100"
      }
    ]
  }
}
```

#### POST with JSON
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/users",
  "authentication": "none",
  "sendBody": true,                     // Needed for a body, default false
  "contentType": "json",                // Shows when sendBody=true
  "specifyBody": "json",                // Shows when contentType=json
  "jsonBody": "={{ { name: 'John Doe', email: 'john@example.com' } }}"
}
```

### IF Node Examples

#### String Comparison (Binary)
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.status }}",
        "rightValue": "active",  // Binary: needs rightValue
        "operator": {"type": "string", "operation": "equals"}
      }
    ]
  }
}
```

#### Empty Check (Unary)
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.email }}",
        "rightValue": "",  // Not used - unary operator
        "operator": {"type": "string", "operation": "empty", "singleValue": true}
      }
    ]
  }
}
```
