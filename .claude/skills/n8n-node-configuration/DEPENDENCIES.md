# Property Dependencies Guide

Deep dive into n8n property dependencies and displayOptions mechanism.

---

## What Are Property Dependencies?

**Definition**: Rules that control when fields are visible or required based on other field values.

**Mechanism**: `displayOptions` in node schema

**Purpose**:
- Show relevant fields only
- Hide irrelevant fields
- Simplify configuration UX
- Prevent invalid configurations

---

## displayOptions Structure

### Basic Format

```javascript
{
  "name": "fieldName",
  "type": "string",
  "displayOptions": {
    "show": {
      "otherField": ["value1", "value2"]
    }
  }
}
```

**Translation**: Show `fieldName` when `otherField` equals "value1" OR "value2"

### Show vs Hide

#### show (Most Common)

**Show field when condition matches**:
```javascript
{
  "name": "contentType",
  "displayOptions": {
    "show": {
      "sendBody": [true]
    }
  }
}
```

**Meaning**: Show `contentType` when `sendBody = true`

#### hide (Less Common)

**Hide field when condition matches**:
```javascript
{
  "name": "advanced",
  "displayOptions": {
    "hide": {
      "simpleMode": [true]
    }
  }
}
```

**Meaning**: Hide `advanced` when `simpleMode = true`

### Multiple Conditions (AND Logic)

```javascript
{
  "name": "jsonBody",
  "displayOptions": {
    "show": {
      "sendBody": [true],
      "contentType": ["json"],
      "specifyBody": ["json"]
    }
  }
}
```

**Meaning**: Show `jsonBody` when:
- `sendBody = true` AND
- `contentType = json` AND
- `specifyBody = json`

**All conditions must match** (AND logic)

### Multiple Values (OR Logic)

```javascript
{
  "name": "someField",
  "displayOptions": {
    "show": {
      "method": ["POST", "PUT", "PATCH"]
    }
  }
}
```

**Meaning**: Show `someField` when:
- `method = POST` OR
- `method = PUT` OR
- `method = PATCH`

**Any value matches** (OR logic)

---

## Common Dependency Patterns

### Pattern 1: Boolean Toggle

**Use case**: Optional feature flag

**Example**: HTTP Request sendBody
```javascript
// Field: sendBody (boolean)
{
  "name": "sendBody",
  "type": "boolean",
  "default": false
}

// Field: contentType (depends on sendBody)
{
  "name": "contentType",
  "displayOptions": {
    "show": {
      "sendBody": [true]
    }
  }
}
```

**Flow**:
1. User sees sendBody checkbox
2. When checked → contentType and the body fields appear
3. When unchecked → contentType and the body fields hide

### Pattern 2: Resource/Operation Cascade

**Use case**: Different operations show different fields

**Example**: Slack message operations
```javascript
// Operation: post
{
  "name": "select",
  "displayOptions": {
    "show": {
      "resource": ["message"],
      "operation": ["post"]
    }
  }
}

// Operation: update
{
  "name": "ts",
  "displayOptions": {
    "show": {
      "resource": ["message"],
      "operation": ["update"]
    }
  }
}
```

**Flow**:
1. User selects resource="message"
2. User selects operation="post" → sees select, then channelId or user
3. User changes to operation="update" → select hides, ts shows (channelId stays)

### Pattern 3: Type-Specific Configuration

**Use case**: Different types need different fields

**Example**: IF node conditions (v2+)
```javascript
// Binary string operation: rightValue is compared
{
  "leftValue": "={{ $json.status }}",
  "rightValue": "active",
  "operator": {"type": "string", "operation": "equals"}  // also notEquals, contains
}

// Unary operation (empty, notEmpty): rightValue is not used
{
  "leftValue": "={{ $json.email }}",
  "rightValue": "",
  "operator": {"type": "string", "operation": "empty", "singleValue": true}
}
```

The operator inside each condition decides which values count; there is no separate parameter per type.

### Pattern 4: Method-Specific Fields

**Use case**: HTTP requests need different fields

**Example**: HTTP Request
```javascript
// Query parameters (all methods can have)
{
  "name": "queryParameters",
  "displayOptions": {
    "show": {
      "sendQuery": [true]
    }
  }
}

// Form fields (only for one body type)
{
  "name": "bodyParameters",
  "displayOptions": {
    "show": {
      "sendBody": [true],
      "contentType": ["multipart-form-data"]
    }
  }
}
```

`sendBody` itself is visible for every method, also for GET. Set it for POST, PUT and PATCH (and DELETE where the API wants a body).

---

## Finding Property Dependencies

### Using get_node with search_properties Mode

```javascript
// Find properties related to "body"
get_node({
  nodeType: "nodes-base.httpRequest",
  mode: "search_properties",
  propertyQuery: "body"
});
```

### Using get_node with Full Detail

```javascript
// Get complete schema with displayOptions
get_node({
  nodeType: "nodes-base.httpRequest",
  detail: "full"
});
```

### When to Use

**✅ Use when**:
- Validation fails with "missing field" but you don't see that field
- A field appears/disappears unexpectedly
- You need to understand what controls field visibility
- Building dynamic configuration tools

**❌ Don't use when**:
- Simple configuration (use `get_node` with standard detail)
- Just starting configuration
- Field requirements are obvious

---

## Complex Dependency Examples

### Example 1: HTTP Request Complete Flow

**Scenario**: Configuring POST with JSON body

**Step 1**: Set method
```javascript
{
  "method": "POST"
  // sendBody is visible, default false
}
```

**Step 2**: Enable body
```javascript
{
  "method": "POST",
  "sendBody": true
  // → contentType becomes visible
}
```

**Step 3**: Configure body
```javascript
{
  "method": "POST",
  "sendBody": true,
  "contentType": "json",
  // → specifyBody becomes visible
  "specifyBody": "json"
  // → jsonBody becomes visible
}
```

**Step 4**: Add content
```javascript
{
  "method": "POST",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: 'John', email: 'john@example.com' } }}"
}
// ✅ Valid, and the body is sent
```

**Dependency chain**:
```
sendBody=true
  → contentType visible
    → contentType=json
      → specifyBody visible
        → specifyBody=json
          → jsonBody visible (you must fill it)
```

**Validation does not check this chain**: steps 1 to 3, or a `body: {...}` object instead of `jsonBody`, are also reported as valid and send an empty body. Compare your fields with `visibleProperties` in the `validate_node` result.

### Example 2: IF Node Operator Dependencies

**Scenario**: String comparison with different operators (IF 2.2; `conditions.options.version` is `3` on 2.3 and `4` on 2.4)

**Binary operator** (equals):
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.status }}",  // required
        "rightValue": "active",              // required
        "operator": {"type": "string", "operation": "equals"}
        // → singleValue should NOT be set
      }
    ]
  }
}
```

**Unary operator** (empty):
```javascript
{
  "conditions": {
    "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
    "combinator": "and",
    "conditions": [
      {
        "leftValue": "={{ $json.email }}",   // required
        "rightValue": "",                    // not used
        "operator": {"type": "string", "operation": "empty", "singleValue": true}
      }
    ]
  }
}
```

**Dependency table**:

| Operator | leftValue | rightValue | singleValue |
|---|---|---|---|
| equals | Required | Required | Not set |
| notEquals | Required | Required | Not set |
| contains | Required | Required | Not set |
| empty | Required | Not used | true |
| notEmpty | Required | Not used | true |

### Example 3: Slack Operation Matrix

**Scenario**: Different Slack operations show different fields

```javascript
// post message
{
  "resource": "message",
  "operation": "post"
  // Shows: select (required), channelId (required), messageType, text (required)
}

// update message
{
  "resource": "message",
  "operation": "update"
  // Shows: channelId (required), ts (required), messageType, text (required)
}

// delete message
{
  "resource": "message",
  "operation": "delete"
  // Shows: select, channelId (required), timestamp (required)
  // Hides: messageType, text, attachments, blocksUi
}

// get the permalink of a message (there is no message/get operation)
{
  "resource": "message",
  "operation": "getPermalink"
  // Shows: channelId (required), timestamp (required)
  // Hides: messageType, text, attachments, blocksUi
}
```

**Field visibility matrix**:

| Field | post | update | delete | getPermalink |
|---|---|---|---|---|
| select | Required | Hidden | Required | Hidden |
| channelId | Required | Required | Required | Required |
| text | Required | Required | Hidden | Hidden |
| ts | Hidden | Required | Hidden | Hidden |
| timestamp | Hidden | Hidden | Required | Required |
| attachments | With `messageType: "attachment"` | Hidden | Hidden | Hidden |
| blocksUi | With `messageType: "block"` | With `messageType: "block"` | Hidden | Hidden |

A missing `channelId` is not reported by `validate_node` for `post` and `getPermalink`. For `update` and `delete` it is reported under the old name `channel`: set `channelId`. For `delete` it also asks for `ts`, although the node's field is `timestamp`: trust `visibleProperties`.

---

## Nested Dependencies

### What Are They?

**Definition**: Dependencies that build on each other: one field reveals the next, which decides the shape of a third

**Example**: HTTP Request contentType controls which body field is used

```javascript
{
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  // → jsonBody expects a JSON object
  "jsonBody": "={{ { key: 'value' } }}"
}

{
  "sendBody": true,
  "contentType": "multipart-form-data",
  // → bodyParameters expects a list of form fields
  "bodyParameters": {
    "parameters": [
      {
        "parameterType": "formData",
        "name": "field1",
        "value": "value1"
      }
    ]
  }
}
```

### How to Handle

**Strategy**: Configure parent first, then children

```javascript
// Step 1: Parent
{
  "sendBody": true,
  "contentType": "json",  // Set parents first
  "specifyBody": "json"
}

// Step 2: Children (structure determined by parent)
{
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { key: 'value' } }}"  // JSON object format
}
```

---

## Auto-Sanitization and Dependencies

### What Auto-Sanitization Fixes

**Operator structure issues** (IF/Filter/Switch nodes), but only on nodes that an operation of `n8n_update_partial_workflow` touches (`addNode`, `updateNode`, `patchNodeField`):

**Example**: singleValue property
```javascript
// You configure (missing singleValue)
{
  "type": "string",
  "operation": "empty"
  // Missing singleValue
}

// Auto-sanitization adds it when an update operation touches this node
{
  "type": "string",
  "operation": "empty",
  "singleValue": true  // ✅ Added automatically
}
```

`n8n_create_workflow` stores the node as given, and updates to other nodes leave it as it is. So this is only a safety net: write `singleValue: true` for unary operators yourself.

### What It Doesn't Fix

**Missing required fields**:
```javascript
// You configure (missing select and channelId)
{
  "resource": "message",
  "operation": "post",
  "messageType": "text",
  "text": "Hello"
  // Missing required fields: select, channelId
}

// Auto-sanitization does NOT add
// You must add them yourself
{
  "resource": "message",
  "operation": "post",
  "select": "channel",    // ← You must add
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},  // ← You must add
  "messageType": "text",
  "text": "Hello"
}
```

---

## Troubleshooting Dependencies

### Problem 1: "Field X is required but not visible"

**Error**:
```json
{
  "type": "missing_required",
  "property": "select",
  "message": "Required property 'Send Message To' cannot be empty"
}
```

**But you don't see a select field in your configuration!** (Here: a Slack message with the old `channel` field.)

**Solution**:
```javascript
// Check field dependencies using search_properties
get_node({
  nodeType: "nodes-base.slack",
  mode: "search_properties",
  propertyQuery: "select"
});

// Find that select shows for message/post and controls channelId
// Add select and channelId
{
  "resource": "message",
  "operation": "post",
  "select": "channel",  // ← Now channelId appears!
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},
  "messageType": "text",
  "text": "Hello"
}
```

### Problem 2: "Field disappears when I change operation"

**Scenario**:
```javascript
// Working configuration
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},
  "messageType": "text",
  "text": "Hello"
}

// Change operation
{
  "resource": "message",
  "operation": "update",  // Changed
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},  // Still needed
  "messageType": "text",
  "text": "Updated"       // Still here
  // Missing: ts (required for update!)
}
```

**Validation error**: "Message timestamp (ts) is required to update a message"

**Why**: Different operation = different required fields

**Solution**:
```javascript
// Check requirements for new operation
get_node({
  nodeType: "nodes-base.slack"
});

// Configure for update operation
{
  "resource": "message",
  "operation": "update",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},  // Required for update
  "ts": "1700000000.000100",  // Required for update
  "messageType": "text",
  "text": "Updated"
}
```

### Problem 3: "Validation passes but field doesn't save"

**Scenario**: The field is not visible with the current settings, so the node does not use it

**Example**:
```javascript
// Configure
{
  "method": "POST",
  "sendBody": true,
  "body": {...}      // ❌ Not visible for a JSON body, not used
}

// validate_node: valid: true
// At runtime: the request goes out with an EMPTY body
```

**Solution**: Respect dependencies from the start

```javascript
// Correct approach - check property dependencies
get_node({
  nodeType: "nodes-base.httpRequest",
  mode: "search_properties",
  propertyQuery: "body"
});

// See that the JSON body lives in jsonBody and needs contentType and specifyBody
{
  "method": "POST",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: $json.name } }}"
}
// Then check that jsonBody appears in visibleProperties of the validate_node result
```

---

## Advanced Patterns

### Pattern 1: Conditional Required with Fallback

**Example**: Channel can be a fixed value OR an expression

```javascript
// Option 1: Fixed value
{
  "channelId": {"__rl": true, "mode": "name", "value": "#general"}
}

// Option 2: Expression
{
  "channelId": {"__rl": true, "mode": "name", "value": "={{ $json.channelName }}"}
}

// Validation accepts both
```

### Pattern 2: Mutually Exclusive Fields

**Example**: Use either ID or name, not both

```javascript
// Use the channel ID
{
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"}
}

// OR use the channel name
{
  "channelId": {"__rl": true, "mode": "name", "value": "#general"}
}

// mode decides how value is read
```

### Pattern 3: Progressive Complexity

**Example**: Simple mode vs advanced mode

```javascript
// Simple mode
{
  "mode": "simple",
  "text": "={{$json.message}}"
  // Advanced fields hidden
}

// Advanced mode
{
  "mode": "advanced",
  "attachments": [...],
  "blocks": [...],
  "metadata": {...}
  // Simple field hidden, advanced fields shown
}
```

---

## Best Practices

### ✅ Do

1. **Check dependencies when stuck**
   ```javascript
   get_node({nodeType: "...", mode: "search_properties", propertyQuery: "..."});
   ```

2. **Configure parent properties first**
   ```javascript
   // First: method, resource, operation
   // Then: dependent fields
   ```

3. **Validate after changing operation**
   ```javascript
   // Operation changed → requirements changed
   validate_node({nodeType: "...", config: {...}, profile: "runtime"});
   ```

4. **Read validation errors for dependency hints**
   ```
   Error: "Required property 'Send Message To' cannot be empty" (property: select)
   → Hint: Set select="channel" to enable channelId
   ```

### ❌ Don't

1. **Don't ignore dependency errors**
   ```javascript
   // Field missing in visibleProperties → Check displayOptions
   ```

2. **Don't hardcode all possible fields**
   ```javascript
   // Bad: Adding fields that will be hidden
   ```

3. **Don't assume operations are identical**
   ```javascript
   // Each operation has unique requirements
   ```

---

## Summary

**Key Concepts**:
- `displayOptions` control field visibility
- `show` = field appears when conditions match
- `hide` = field disappears when conditions match
- Multiple conditions = AND logic
- Multiple values = OR logic

**Common Patterns**:
1. Boolean toggle (sendBody → contentType and body fields)
2. Resource/operation cascade (different operations → different fields)
3. Type-specific config (string vs boolean conditions)
4. Method-specific fields (query parameters vs body fields)

**Troubleshooting**:
- Field required but not visible → Check dependencies
- Field disappears after change → Operation changed requirements
- Field has no effect → Hidden by dependencies, compare with `visibleProperties`

**Tools**:
- `get_node({mode: "search_properties"})` - Find property dependencies
- `get_node({detail: "full"})` - See complete schema with displayOptions
- `get_node` - See operation requirements (standard detail)
- Validation errors - Hints about dependencies

**Related Files**:
- **[SKILL.md](SKILL.md)** - Main configuration guide
- **[OPERATION_PATTERNS.md](OPERATION_PATTERNS.md)** - Common patterns by node type

---

## Quick Reference: displayOptions and Common Dependency Patterns

A condensed introduction to the displayOptions mechanism and the three most common dependency patterns, plus how to find them.

### displayOptions Mechanism

**Fields have visibility rules**:

```javascript
{
  "name": "jsonBody",
  "displayOptions": {
    "show": {
      "sendBody": [true],
      "contentType": ["json"],
      "specifyBody": ["json"]
    }
  }
}
```

**Translation**: "jsonBody" field shows when:
- sendBody = true AND
- contentType = json AND
- specifyBody = json

### Common Dependency Patterns

#### Pattern 1: Boolean Toggle

**Example**: HTTP Request sendBody
```javascript
// sendBody controls body visibility
{
  "sendBody": true   // → contentType and the body fields appear
}
```

#### Pattern 2: Operation Switch

**Example**: Slack resource/operation
```javascript
// Different operations → different fields
{
  "resource": "message",
  "operation": "post"
  // → Shows: select, channelId, messageType, text, etc.
}

{
  "resource": "message",
  "operation": "update"
  // → Shows: channelId, ts, messageType, text (different fields!)
}
```

#### Pattern 3: Type Selection

**Example**: IF node conditions (the `operator` object of a condition)
```javascript
{
  "type": "string",
  "operation": "contains"
  // → Uses: leftValue, rightValue
}

{
  "type": "boolean",
  "operation": "true",
  "singleValue": true
  // → Uses: leftValue only; each type has its own operators
}
```

### Finding Property Dependencies

**Use get_node with search_properties mode**:
```javascript
get_node({
  nodeType: "nodes-base.httpRequest",
  mode: "search_properties",
  propertyQuery: "body"
});

// Returns property paths matching "body" with descriptions
```

**Or use full detail for complete schema**:
```javascript
get_node({
  nodeType: "nodes-base.httpRequest",
  detail: "full"
});

// Returns complete schema with displayOptions rules
```

**Use this when**: Validation fails and you don't understand why field is missing/required

---

## Handling Conditional Requirements

How to discover and satisfy fields that are required only under certain conditions.

### Example: HTTP Request Body

**Scenario**: jsonBody field required, but only sometimes

**Rule**:
```
jsonBody is needed when:
  - sendBody = true AND
  - contentType = json AND
  - specifyBody = json
```

**How to discover**:
```javascript
// Option 1: Read the validation result
validate_node({nodeType: "nodes-base.httpRequest", config: {...}, profile: "runtime"});
// No error for a missing body: compare your fields with visibleProperties

// Option 2: Search for the property
get_node({
  nodeType: "nodes-base.httpRequest",
  mode: "search_properties",
  propertyQuery: "body"
});
// Shows: body properties with their visibility rules

// Option 3: Set the parents step by step
// sendBody, then contentType, then specifyBody: visibleProperties lists the next field each time
```

### Example: IF Node singleValue

**Scenario**: singleValue property appears for unary operators

**Rule**:
```
singleValue must be true when:
  - operation IN (empty, notEmpty, true, false, exists, notExists)
```

**Set it yourself.** Auto-sanitization adds it only when an operation of `n8n_update_partial_workflow` touches the node, not on `n8n_create_workflow`.

**Manual check**:
```javascript
get_node({
  nodeType: "nodes-base.if",
  detail: "full"
});
// Shows complete schema with operator-specific rules
```
