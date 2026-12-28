# n8n Node Configuration

Expert guidance for operation-aware node configuration with property dependencies.

## Overview

**Skill Name**: n8n Node Configuration
**Priority**: Medium
**Purpose**: Teach operation-aware configuration with progressive discovery and dependency awareness

## The Problem This Solves

Node configuration patterns:

- get_node is the primary discovery tool
- Standard detail is enough for most configurations

**Key insight**: Most configurations only need standard detail, not full schema!

## What This Skill Teaches

### Core Concepts

1. **Operation-Aware Configuration**
   - Resource + operation determine required fields
   - Different operations = different requirements
   - Always check requirements when changing operation

2. **Property Dependencies**
   - Fields appear/disappear based on other field values
   - displayOptions control visibility
   - Conditional required fields
   - Understanding dependency chains

3. **Progressive Discovery**
   - Start with get_node standard detail
   - Escalate to get_node({mode: "search_properties"}) if needed
   - Use get_node({detail: "full"}) only when necessary
   - Right tool for right job

4. **Configuration Workflow**
   - Identify → Discover → Configure → Validate → Iterate
   - Expect several validation cycles
   - Read errors for dependency hints

5. **Common Patterns**
   - Resource/operation nodes (Slack, Sheets)
   - HTTP-based nodes (HTTP Request, Webhook)
   - Database nodes (Postgres, MySQL)
   - Conditional logic nodes (IF, Switch)

## File Structure

```
n8n-node-configuration/
├── SKILL.md
│   Main configuration guide
│   - Configuration philosophy (progressive disclosure)
│   - Core concepts (operation-aware, dependencies)
│   - Configuration workflow (8-step process)
│   - get_node vs get_node({detail: "full"})
│   - Property dependencies deep dive
│   - Common node patterns (4 categories)
│   - Operation-specific examples
│   - Conditional requirements
│   - Anti-patterns and best practices
│
├── DEPENDENCIES.md
│   Property dependencies reference
│   - displayOptions mechanism
│   - show vs hide rules
│   - Multiple conditions (AND logic)
│   - Multiple values (OR logic)
│   - 4 common dependency patterns
│   - Using get_node({mode: "search_properties"})
│   - Complex dependency examples
│   - Nested dependencies
│   - Auto-sanitization interaction
│   - Troubleshooting guide
│   - Advanced patterns
│
├── OPERATION_PATTERNS.md
│   Common configurations by node type
│   - HTTP Request (GET/POST/PUT/DELETE)
│   - Webhook (basic/auth/response)
│   - Slack (post/update/create)
│   - Gmail (send/get)
│   - Postgres (query/insert/update)
│   - Set (values/mapping)
│   - Code (per-item/all-items)
│   - IF (string/number/boolean)
│   - Switch (rules/fallback)
│   - OpenAI (message a model)
│   - Schedule (daily/interval/cron)
│   - Gotchas and tips for each
│
├── NATIVE_NODES.md
│   Native nodes that replace Code
│   - Job-to-node table
│   - Parameters and traps per node
│   - Node settings (executeOnce, alwaysOutputData, notes)
│
├── NODE_FAMILY_GOTCHAS.md
│   Silent runtime traps by node family
│   - Switch, Merge, Database, Slack, Webhook, Schedule Trigger
│
└── README.md (this file)
    Skill metadata
```

**Total**: 6 files

## Tool Usage Pattern

**Discovery pattern**:
```
search_nodes → get_node
```

**Configuration cycle**:
```
get_node → configure → validate → iterate
```

## Key Insights

### 1. Progressive Disclosure Works

Most configurations don't need the full schema: get_node with standard detail is enough.

**Strategy**:
1. Start with standard detail
2. Escalate to search_properties mode if stuck
3. Use full schema only when necessary

### 2. Operations Determine Requirements

**Same node, different operation = different requirements**

Example: Slack message
- `operation="post"` → needs select + channelId + text
- `operation="update"` → needs channelId + ts + text (different!)

### 3. Dependencies Control Visibility

**Fields appear/disappear based on other values**

Example: HTTP Request
- `sendBody=false` → body fields hidden
- `sendBody=true` → contentType, specifyBody and jsonBody appear one after the other

### 4. Configuration is Iterative

Configuration is iterative, not one-shot.

**Normal workflow**:
1. Configure the required fields, then every parameter that steers the behaviour
2. Validate → error
3. Add missing field
4. Validate → error
5. Adjust value
6. Validate → valid ✅, and every field you set appears in `visibleProperties`

### 5. Common Gotchas Exist

**Top 5 gotchas** from patterns:
1. Webhook data under `$json.body` (not `$json`)
2. POST needs `sendBody: true` and the JSON in `jsonBody`
3. Slack channel goes into `channelId` (`mode: "name"` with `#name`, or `mode: "id"`)
4. SQL parameterized queries (injection prevention)
5. Timezone must be explicit, in the workflow settings (schedule nodes)

## Usage Examples

### Example 1: Basic Configuration Flow

```javascript
// Step 1: Get standard info
const info = get_node({
  nodeType: "nodes-base.slack"
});

// Step 2: Configure for operation
{
  "resource": "message",
  "operation": "post",
  "select": "channel",
  "channelId": {"__rl": true, "mode": "name", "value": "#general"},
  "messageType": "text",
  "text": "Hello!"
}

// Step 3: Validate
validate_node({nodeType: "nodes-base.slack", config: {...}, profile: "runtime"});
// ✅ Valid!
```

### Example 2: Handling Dependencies

```javascript
// Step 1: Configure HTTP POST
{
  "method": "POST",
  "url": "https://api.example.com/create"
}

// Step 2: Validate → valid, but the request has no body
// Step 3: Check dependencies
get_node({
  nodeType: "nodes-base.httpRequest",
  mode: "search_properties",
  propertyQuery: "body"
});
// Shows: contentType visible when sendBody=true, then specifyBody and jsonBody

// Step 4: Fix
{
  "method": "POST",
  "url": "https://api.example.com/create",
  "sendBody": true,
  "contentType": "json",
  "specifyBody": "json",
  "jsonBody": "={{ { name: $json.name } }}"
}
// ✅ Valid, and jsonBody appears in visibleProperties
```

### Example 3: Operation Change

```javascript
// Initial config (post operation)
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
  "operation": "update",  // Changed!
  // Need to check new requirements
}

// Get standard info for update operation
get_node({nodeType: "nodes-base.slack"});
// Shows: channelId and ts required, no select

// Correct config
{
  "resource": "message",
  "operation": "update",
  "channelId": {"__rl": true, "mode": "id", "value": "C0123456789"},
  "ts": "1700000000.000100",
  "messageType": "text",
  "text": "Updated"
}
```

## When This Skill Activates

**Trigger phrases**:
- "how to configure"
- "what fields are required"
- "property dependencies"
- "get_node vs get_node({detail: "full"})"
- "operation-specific"
- "field not visible"

**Common scenarios**:
- Configuring new nodes
- Understanding required fields
- Field appears/disappears unexpectedly
- Choosing between discovery tools
- Switching operations
- Learning common patterns

## Integration with Other Skills

### Works With:
- **n8n MCP Tools Expert** - How to call discovery tools correctly
- **n8n Validation Expert** - Interpret missing_required errors
- **n8n Expression Syntax** - Configure expression fields
- **n8n Workflow Patterns** - Apply patterns with proper node config

### Complementary:
- Use MCP Tools Expert to learn tool selection
- Use Validation Expert to fix configuration errors
- Use Expression Syntax for dynamic field values
- Use Workflow Patterns to understand node relationships

## Testing

**Scenarios to try by hand** (this folder contains no evaluation files):

1. **Property dependencies**
   - Tests understanding of displayOptions
   - Guides to get_node({mode: "search_properties"})
   - Explains conditional requirements

2. **Operation-specific configuration**
   - Tests operation-aware configuration
   - Identifies resource + operation pattern
   - References OPERATION_PATTERNS.md

3. **Conditional fields**
   - Tests unary vs binary operators
   - Explains singleValue dependency
   - Mentions auto-sanitization

4. **Standard vs full detail**
   - Tests tool selection knowledge
   - Explains progressive disclosure

## Success Metrics

**Before this skill**:
- Using get_node({detail: "full"}) for everything (slow, overwhelming)
- Not understanding property dependencies
- Confused when fields appear/disappear
- Not aware of operation-specific requirements
- Trial and error configuration

**After this skill**:
- Start with get_node standard detail
- Understand displayOptions mechanism
- Predict field visibility based on dependencies
- Check requirements when changing operations
- Systematic configuration approach
- Know common patterns by node type

## Coverage

**Node types covered**: Frequently used nodes

| Category | Nodes | Coverage |
|---|---|---|
| HTTP/API | HTTP Request, Webhook | Complete |
| Communication | Slack, Gmail | Common operations |
| Database | Postgres, MySQL | CRUD operations |
| Transform | Set, Code | All modes |
| Conditional | IF, Switch | All operator types |
| AI | OpenAI | Message a model |
| Schedule | Schedule Trigger | All modes |

## Related Documentation

- **n8n-mcp MCP Server**: Provides discovery tools
- **n8n Node API**: get_node, get_node({mode: "search_properties"}), get_node({detail: "full"})
- **n8n Schema**: displayOptions mechanism, property definitions

## Version History

- **v1.0** (2025-10-20): Initial implementation
  - SKILL.md with configuration workflow
  - DEPENDENCIES.md with displayOptions deep dive
  - OPERATION_PATTERNS.md with 20+ node patterns
  - 4 evaluation scenarios (upstream repository only)

## Author

Conceived by Romuald Członkowski - [aiadvisors.pl/en](https://aiadvisors.pl/en)

Part of the n8n-skills meta-skill collection.
