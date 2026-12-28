# n8n Code JavaScript

Expert guidance for writing JavaScript code in n8n Code nodes.

---

## Purpose

Teaches how to write effective JavaScript in n8n Code nodes, avoid common errors, and use built-in functions effectively.

---

## Activates On

**Trigger keywords**:
- "javascript code node"
- "write javascript in n8n"
- "code node javascript"
- "$input syntax"
- "$json syntax"
- "this.helpers.httpRequest" / "$helpers.httpRequest"
- "DateTime luxon"
- "code node error"
- "webhook data code"
- "return format code node"

**Common scenarios**:
- Writing JavaScript code in Code nodes
- Troubleshooting Code node errors
- Making HTTP requests from code
- Working with dates and times
- Accessing webhook data
- Choosing between All Items and Each Item mode

---

## What You'll Learn

### Quick Start
- Mode selection (All Items vs Each Item)
- Data access patterns ($input.all() and $input.first() in All Items mode, $input.item in Each Item mode)
- Correct return format: `[{json: {...}}]` (All Items), `{json: {...}}` (Each Item)
- Webhook data structure (.body nesting)
- Built-in functions overview

### Data Access Mastery
- $input.all() - Batch operations (most common)
- $input.first() - Single item operations
- $input.item - Each Item mode processing
- $node - Reference other workflow nodes
- **Critical gotcha**: Webhook data under `.body`

### Common Patterns (Production-Tested)
1. Multi-source Data Aggregation
2. Regex Filtering & Pattern Matching
3. Markdown Parsing & Structured Extraction
4. JSON Comparison & Validation
5. CRM Data Transformation
6. Release Information Processing
7. Array Transformation with Context
8. Slack Block Kit Formatting
9. Top N Filtering & Ranking
10. String Aggregation & Reporting

### Error Prevention
Top 7 errors to avoid:
1. **Empty code / missing return**
2. **Expression syntax confusion** (using `{{}}` in code)
3. **Incorrect return format** (a primitive, or an array in Each Item mode)
4. **Unmatched brackets** (string escaping issues)
5. **Missing null checks** (crashes on undefined)
6. **Auth helpers blocked** (`httpRequestWithAuthentication` throws `UnsupportedFunctionError`)
7. **`$env` blocked** (the default since n8n 2.0)

### Built-in Functions
- **this.helpers.httpRequest()** - Make HTTP requests (the bare `$helpers` global is undefined in the task-runner sandbox; prefer the HTTP Request node for anything beyond a trivial unauthenticated GET)
- **DateTime (Luxon)** - Advanced date/time operations
- **$jmespath()** - Query JSON structures
- **$getWorkflowStaticData()** - Persistent storage
- Standard JavaScript globals (Math, JSON, console)
- `Buffer` is global; `require('crypto')` only if allowlisted; `URL`, `URLSearchParams` and `fetch` are undefined

---

## File Structure

```
n8n-code-javascript/
├── SKILL.md
│   Overview, quick start, mode selection, best practices
│   - Mode selection guide (All Items vs Each Item)
│   - Data access patterns overview
│   - Return format requirements
│   - Critical webhook gotcha
│   - Error prevention overview
│   - Quick reference checklist
│
├── DATA_ACCESS.md
│   Complete data access patterns
│   - $input.all() - Most common
│   - $input.first() - Very common
│   - $input.item - Each Item mode
│   - $node - Reference other nodes
│   - Webhook data structure (.body nesting)
│   - Choosing the right pattern
│   - Common mistakes to avoid
│
├── COMMON_PATTERNS.md
│   10 production-tested patterns
│   - Pattern 1: Multi-source Aggregation
│   - Pattern 2: Regex Filtering
│   - Pattern 3: Markdown Parsing
│   - Pattern 4: JSON Comparison
│   - Pattern 5: CRM Transformation
│   - Pattern 6: Release Processing
│   - Pattern 7: Array Transformation
│   - Pattern 8: Slack Block Kit
│   - Pattern 9: Top N Filtering
│   - Pattern 10: String Aggregation
│   - Pattern selection guide
│
├── ERROR_PATTERNS.md
│   Top 7 errors with solutions
│   - Error #1: Empty Code / Missing Return
│   - Error #2: Expression Syntax Confusion
│   - Error #3: Incorrect Return Wrapper
│   - Error #4: Unmatched Brackets
│   - Error #5: Missing Null Checks
│   - Error #6: UnsupportedFunctionError (Auth Helpers Blocked)
│   - Error #7: $env Blocked
│   - Error prevention checklist
│   - Quick error reference
│   - Debugging tips
│
├── BUILTIN_FUNCTIONS.md
│   Complete built-in function reference
│   - this.helpers.httpRequest() API reference
│   - DateTime (Luxon) complete guide
│   - $jmespath() JSON querying
│   - $getWorkflowStaticData() persistent storage
│   - Standard JavaScript globals
│   - Available Node.js modules
│   - What's NOT available
│
└── README.md (this file)
    Skill metadata and overview
```

**Total**: 6 files

---

## Coverage

### Mode Selection
- **Run Once for All Items** - Recommended for most use cases
- **Run Once for Each Item** - Specialized cases only
- Decision guide and performance implications

### Data Access
- Most common patterns
- Webhook data structure (critical .body gotcha)
- Safe access patterns with null checks
- When to use which pattern

### Error Prevention
- Top 7 errors
- Clear wrong vs right examples
- Error prevention checklist
- Debugging tips and console.log usage

### Production Patterns
- 10 patterns from real workflows
- Complete working examples
- Use cases and key techniques
- Pattern selection guide

### Built-in Functions
- Complete this.helpers.httpRequest() reference
- DateTime/Luxon operations (formatting, parsing, arithmetic)
- $jmespath() for JSON queries
- Persistent storage with $getWorkflowStaticData()
- Standard JavaScript and Node.js modules

---

## Critical Gotchas Highlighted

### #1: Webhook Data Structure
**Common mistake**: the webhook payload is under `.body` (query parameters are under `.query`)

```javascript
// ❌ WRONG
const name = $json.name;

// ✅ CORRECT
const name = $json.body.name;
```

### #2: Return Format
**All Items mode: `[{json: {...}}]`. Each Item mode: one object `{json: {...}}`**; an array fails there. A bare object auto-wraps in both modes. A primitive (string/number) fails; `null` does not fail but outputs no item. An `onError` setting does not catch a wrong shape: the input items leave unchanged on the success output.

```javascript
// ✅ CANONICAL in All Items mode (fails in Each Item mode)
return [{json: {result: 'success'}}];

// ✅ CANONICAL in Each Item mode (runs in All Items mode too, but prefer the array form there)
return {json: {result: 'success'}};
```

### #3: Expression Syntax
**Don't use `{{}}` in Code nodes**

```javascript
// ❌ WRONG
const value = "{{ $json.field }}";

// ✅ CORRECT
const value = $json.field;
```

---

## Integration with Other Skills

### n8n Expression Syntax
- **Distinction**: Expressions use `{{}}` in OTHER nodes
- **Code nodes**: Use JavaScript directly (no `{{}}`)
- **When to use each**: Code vs expressions decision guide

### n8n MCP Tools Expert
- Find Code node: `search_nodes({query: "code"})`
- Get configuration: `get_node({nodeType: "nodes-base.code"})`
- Validate code: `validate_node({nodeType: "nodes-base.code", config: {...}, profile: "runtime"})`

### n8n Node Configuration
- Mode selection (All Items vs Each Item)
- Language selection (JavaScript vs Python)
- Understanding property dependencies

### n8n Workflow Patterns
- Code nodes in transformation step
- Webhook → Code → API pattern
- Error handling in workflows

### n8n Validation Expert
- Validate Code node configuration
- Handle validation errors
- Auto-fix common issues

---

## When to Use Code Node

Code is the last rung: the service's own node, then a native node for the job, then a short expression inside it, then Code.
Code is right only for a closed list: loops or recursion no node expresses, state across runs, parsing no node handles,
an allowlisted library, heavy all-items work (thousands of items, stated or measured), or one short node (~15 lines)
replacing 4+ glue nodes. Filtering, routing, totals, top-N, dedupe, joins, dates, file formats and API paging have native
nodes. A Code node that stays carries the note `Why Code: <native node considered> — <reason>`. See SKILL.md → "When to Use Code Node".

---

## Quick Reference

### Essential Rules
1. Choose "All Items" mode (recommended)
2. Access data: `$input.all()`, `$input.first()` (All Items), `$input.item` (Each Item)
3. **Return** `[{json: {...}}]` in All Items mode, one `{json: {...}}` in Each Item mode (bare objects auto-wrap; primitives fail; `null` outputs nothing)
4. **Webhook data**: payload under `.body`, query parameters under `.query`
5. **No `{{}}` syntax**: Use JavaScript directly

### Most Common Patterns
- Batch processing → $input.all() + map/filter
- Single item → $input.first()
- Aggregation → reduce()
- HTTP requests → the HTTP Request node; this.helpers.httpRequest() only inside Code logic
- Date handling → DateTime (Luxon)

### Error Prevention
- Always return data
- Check for null/undefined
- Use try-catch for risky operations
- Test with empty input
- Use console.log() for debugging

---

## Related Documentation

- **n8n Code Node Guide**: https://docs.n8n.io/code/code-node/
- **Built-in Methods Reference**: https://docs.n8n.io/code-examples/methods-variables-reference/
- **Luxon Documentation**: https://moment.github.io/luxon/

---

## Version History

- **v1.0** (2025-01-20): Initial implementation
  - SKILL.md with comprehensive overview
  - DATA_ACCESS.md covering all access patterns
  - COMMON_PATTERNS.md with 10 production patterns
  - ERROR_PATTERNS.md covering top 5 errors
  - BUILTIN_FUNCTIONS.md complete reference
  - 5 evaluation scenarios

---

## Author

Conceived by Romuald Członkowski - [aiadvisors.pl/en](https://aiadvisors.pl/en)

Part of the n8n-skills collection.
