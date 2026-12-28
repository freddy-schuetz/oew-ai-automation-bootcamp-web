# n8n Workflow Patterns

Proven architectural patterns for building n8n workflows.

---

## Purpose

Teaches architectural patterns for building n8n workflows. Provides structure, best practices, and proven approaches for common use cases.

## Activates On

- build workflow
- workflow pattern
- workflow architecture
- workflow structure
- webhook processing
- http api
- api integration
- database sync
- ai agent
- chatbot
- scheduled task
- automation pattern

## File Count

7 files

## Priority

**HIGH** - Addresses the most common use cases

## Dependencies

**n8n-mcp tools**:
- search_nodes (find nodes for patterns)
- get_node (understand node operations)
- search_templates (find example workflows)
- tools_documentation with topic "ai_agents_guide" (AI pattern guidance)

**Related skills**:
- n8n MCP Tools Expert (find and configure nodes)
- n8n Expression Syntax (write expressions in patterns)
- n8n Node Configuration (configure pattern nodes)
- n8n Validation Expert (validate pattern implementations)

## Coverage

### The 6 Core Patterns

1. **Webhook Processing** (Most Common)
   - Receive HTTP requests → Process → Respond
   - Critical gotcha: Data under $json.body
   - Authentication, validation, error handling

2. **HTTP API Integration**
   - Fetch from REST APIs → Transform → Store/Use
   - Authentication methods, pagination, rate limiting
   - Error handling and retries

3. **Database Operations**
   - Read/Write/Sync database data
   - Batch processing, transactions, performance
   - Security: parameterized queries, read-only access

4. **AI Agent Workflow**
   - AI agents with tool access and memory
   - 8 AI connection types
   - ANY node can be an AI tool

5. **Scheduled Tasks**
   - Recurring automation workflows
   - Cron schedules, timezone handling
   - Monitoring and error handling

6. **Batch Processing** (in SKILL.md)
   - Process large datasets in chunks with API rate limits
   - SplitInBatches loop, batchSize, nested loops

### Cross-Cutting Concerns

- Data flow patterns (linear, branching, parallel, loops)
- Error handling strategies
- Performance optimization
- Security best practices
- Testing approaches
- Monitoring and logging

## Evaluations

5 scenarios (100% coverage expected):
1. **eval-001**: Webhook workflow structure
2. **eval-002**: HTTP API integration pattern
3. **eval-003**: Database sync pattern
4. **eval-004**: AI agent workflow with tools
5. **eval-005**: Scheduled report generation

## Key Features

✅ **6 Proven Patterns**: Webhook, HTTP API, Database, AI Agent, Scheduled tasks, Batch processing
✅ **Complete Examples**: Working workflow configurations for each pattern
✅ **Best Practices**: Proven approaches from real-world n8n usage
✅ **Common Gotchas**: Documented mistakes and their fixes
✅ **Integration Guide**: How patterns work with other skills
✅ **Template Examples**: Real examples from the n8n template library

## Files

- **SKILL.md** - Pattern overview, selection guide, checklist
- **webhook_processing.md** - Webhook patterns, data structure, auth
- **http_api_integration.md** - REST APIs, pagination, rate limiting
- **database_operations.md** - DB operations, batch processing, security
- **ai_agent_workflow.md** - AI agents, tools, memory, 8 connection types
- **scheduled_tasks.md** - Cron schedules, timezone, monitoring
- **README.md** (this file) - Skill metadata

## Success Metrics

**Expected outcomes**:
- Users select appropriate pattern for their use case
- Workflows follow proven structural patterns
- Common gotchas avoided (webhook $json.body, SQL injection, etc.)
- Proper error handling implemented
- Security best practices followed

## Critical Insights

**Webhook Processing**:
- #1 gotcha: Data under $json.body (not $json directly)
- Must choose response mode: onReceived, lastNode or responseNode

**API Integration**:
- Authentication via credentials (never hardcode!)
- Pagination essential for large datasets
- Rate limiting prevents API bans
- `onError` (`continueErrorOutput` or `continueRegularOutput`) for error handling

**Database Operations**:
- Always use parameterized queries (SQL injection prevention)
- Batch processing for large datasets
- Read-only access for AI tools
- Transaction handling for multi-step operations (one Execute Query node with `options.queryBatching: "transaction"`)

**AI Agents**:
- 8 AI connection types (ai_languageModel, ai_tool, ai_memory, etc.)
- ANY node can be an AI tool (connect to ai_tool port)
- Memory essential for conversations (Simple Memory recommended)
- Tool descriptions critical (AI uses them to decide when to call)

**Scheduled Tasks**:
- Set workflow timezone explicitly (DST handling)
- Prevent overlapping executions (use locks)
- Error Trigger workflow for alerts
- Batch processing for large data

## Workflow Creation Checklist

Every pattern follows this checklist:

### Planning Phase
- [ ] Identify the pattern (webhook, API, database, AI, scheduled, batch)
- [ ] Look for a fitting template first (search_templates)
- [ ] List required nodes (use search_nodes)
- [ ] Understand data flow (input → transform → output)
- [ ] Plan error handling strategy

### Implementation Phase
- [ ] Create workflow with appropriate trigger
- [ ] Add data source nodes
- [ ] Configure authentication/credentials
- [ ] Add transformation nodes (native first: Filter, IF, Summarize, Merge…; Code only with a `Why Code:` note)
- [ ] Add output/action nodes
- [ ] Configure error handling

### Validation Phase
- [ ] Validate each node configuration
- [ ] Validate complete workflow
- [ ] Test with sample data
- [ ] Handle edge cases

### Deployment Phase
- [ ] Review workflow settings (`settings.timezone` when dates or schedules matter)
- [ ] Document workflow with sticky notes
- [ ] Go through the security checklist
- [ ] Publish sub-workflows and the error workflow first
- [ ] Activate workflow
- [ ] Monitor first executions

## Real Template Examples

**Weather to Slack** (Template #2947):
```
Schedule (daily 8 AM) → HTTP Request (weather) → Slack (message built with expressions)
```

Use `search_templates` to find examples for your use case!

## Integration with Other Skills

**Pattern Selection** (this skill):
1. Identify use case
2. Select appropriate pattern
3. Follow pattern structure

**Node Discovery** (n8n MCP Tools Expert):
4. Find nodes for pattern (search_nodes)
5. Understand node operations (get_node)

**Implementation** (n8n Expression Syntax + Node Configuration):
6. Write expressions ({{$json.body.field}})
7. Configure nodes properly

**Validation** (n8n Validation Expert):
8. Validate workflow structure
9. Fix validation errors

## Last Updated

2025-10-20

---

**Part of**: n8n-skills repository
**Conceived by**: Romuald Członkowski - [aiadvisors.pl/en](https://aiadvisors.pl/en)
