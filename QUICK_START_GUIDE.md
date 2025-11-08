# Quick Start Guide: Agent-Native Development with Claude Code

**Purpose**: Get from zero to first feature in 1 week
**For**: Developers using Claude Code (local/cloud) with React SaaS or Rust/C++ VST projects

---

## Prerequisites

- [ ] Claude Code installed (local or cloud access at https://claude.ai/code)
- [ ] Project repository initialized
- [ ] Node.js 20+ (for MCP servers)
- [ ] Git configured

---

## Day 1: Project Structure Setup

### Step 1: Create Directory Structure

```bash
# In your project root
mkdir -p .claude/commands .claude/hooks
mkdir -p .agent-workspace/intermediate .agent-workspace/snapshots
mkdir -p servers/project-context servers/eval-runner
mkdir -p skills
mkdir -p .ai-context
mkdir -p .ai-metrics/commits

# Add to .gitignore
cat >> .gitignore << 'EOF'

# Agent workspace (ephemeral, never commit)
.agent-workspace/

# AI metrics (optional: commit aggregates, ignore raw data)
.ai-metrics/commits/
EOF
```

### Step 2: Create Claude Code Configuration

```bash
cat > .claude/claude.md << 'EOF'
# Claude Code Configuration

## MCP Servers

### project-context
- **Purpose**: Provides project structure, scope definition, module search
- **Command**: `tsx servers/project-context/index.ts`

### eval-runner
- **Purpose**: Executes tests and evaluations
- **Command**: `tsx servers/eval-runner/index.ts`

## Workflow Rules

1. **Always define scope before implementation** using `/scope` command
2. **Side Effect Index (SEI) must be 0** for all commits
3. **All evals must pass** before committing
4. **Token efficiency target**: <5,000 tokens per feature

## Available Skills

- `skills/define-scope/`: Create feature scope manifest
- `skills/run-evals/`: Execute and summarize evaluations

EOF
```

### Step 3: Create MCP Server Stub (project-context)

```bash
cat > servers/project-context/index.ts << 'EOF'
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import {
  ListToolsRequestSchema,
  CallToolRequestSchema
} from '@modelcontextprotocol/sdk/types.js';
import * as fs from 'fs/promises';
import * as path from 'path';

const server = new Server(
  {
    name: 'project-context',
    version: '1.0.0'
  },
  {
    capabilities: {
      tools: {}
    }
  }
);

// Tool: searchModules
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: 'searchModules',
        description: 'Search for modules/files in the project by keyword',
        inputSchema: {
          type: 'object',
          properties: {
            query: {
              type: 'string',
              description: 'Search keyword (e.g., "auth", "database")'
            }
          },
          required: ['query']
        }
      },
      {
        name: 'getScope',
        description: 'Get scope definition for a feature',
        inputSchema: {
          type: 'object',
          properties: {
            feature: {
              type: 'string',
              description: 'Feature name (e.g., "user-auth-2fa")'
            }
          },
          required: ['feature']
        }
      }
    ]
  };
});

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  if (name === 'searchModules') {
    const { query } = args as { query: string };

    // Simple file search (enhance as needed)
    const srcDir = path.join(process.cwd(), 'src');
    const files = await searchFiles(srcDir, query);

    return {
      content: [
        {
          type: 'text',
          text: JSON.stringify({
            query,
            results: files,
            count: files.length
          }, null, 2)
        }
      ]
    };
  }

  if (name === 'getScope') {
    const { feature } = args as { feature: string };

    // Check if scope manifest exists
    const manifestPath = path.join(
      process.cwd(),
      '.agent-workspace',
      'scope-manifest.json'
    );

    try {
      const manifest = JSON.parse(await fs.readFile(manifestPath, 'utf-8'));
      if (manifest.feature === feature) {
        return {
          content: [
            {
              type: 'text',
              text: JSON.stringify(manifest, null, 2)
            }
          ]
        };
      }
    } catch (error) {
      // Manifest doesn't exist
    }

    return {
      content: [
        {
          type: 'text',
          text: JSON.stringify({
            error: 'No scope manifest found. Run /scope first.',
            feature
          }, null, 2)
        }
      ]
    };
  }

  throw new Error(`Unknown tool: ${name}`);
});

async function searchFiles(dir: string, query: string): Promise<string[]> {
  const results: string[] = [];

  try {
    const entries = await fs.readdir(dir, { withFileTypes: true });

    for (const entry of entries) {
      const fullPath = path.join(dir, entry.name);

      if (entry.isDirectory()) {
        // Recurse
        const subResults = await searchFiles(fullPath, query);
        results.push(...subResults);
      } else if (entry.name.toLowerCase().includes(query.toLowerCase())) {
        results.push(fullPath);
      }
    }
  } catch (error) {
    // Directory doesn't exist or not accessible
  }

  return results;
}

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error('Project Context MCP server running on stdio');
}

main();
EOF

# Install MCP SDK
npm install --save-dev @modelcontextprotocol/sdk tsx
```

### Step 4: Create Slash Command: /scope

```bash
cat > .claude/commands/scope.md << 'EOF'
# Scope Definition Command

You are helping the user define a feature scope.

## Instructions

1. Ask the user for the feature name (e.g., "user-auth-2fa")
2. Use the `searchModules` MCP tool to find relevant files
3. Ask the user to confirm which modules are in scope
4. Create a scope manifest file at `.agent-workspace/scope-manifest.json`

## Scope Manifest Format

```json
{
  "feature": "feature-name",
  "modules": ["src/components/Auth.tsx", "src/lib/supabase.ts"],
  "boundaries": {
    "noModify": ["src/core/", "src/lib/utils/"],
    "mayModify": ["src/components/", "src/features/"]
  },
  "constraints": ["no-breaking-changes", "maintain-backward-compat"]
}
```

## Example

User: "Add 2FA to user authentication"

Agent:
1. Searches for "auth" modules
2. Finds: `src/features/auth/`, `src/components/AuthForm.tsx`
3. Confirms with user
4. Creates scope manifest
EOF
```

### Step 5: Create Git Pre-Commit Hook

```bash
cat > .claude/hooks/pre-commit.sh << 'BASH_EOF'
#!/bin/bash
# Pre-commit hook: Validate SEI and evals

set -e

# Check if scope manifest exists
if [ ! -f .agent-workspace/scope-manifest.json ]; then
  echo "⚠️  No scope manifest found (acceptable for non-feature commits)"
  exit 0
fi

# Calculate Side Effect Index
SCOPE_FILES=$(jq -r '.modules[]' .agent-workspace/scope-manifest.json)
CHANGED_FILES=$(git diff --cached --name-only)

SEI=0
VIOLATIONS=""

for file in $CHANGED_FILES; do
  if ! echo "$SCOPE_FILES" | grep -q "^$file$"; then
    SEI=$((SEI + 1))
    VIOLATIONS="${VIOLATIONS}\n  - $file"
  fi
done

if [ $SEI -gt 0 ]; then
  echo "❌ Side Effect Index = $SEI (must be 0)"
  echo "Unexpected file changes:$VIOLATIONS"
  echo ""
  echo "Options:"
  echo "  1. Update scope manifest to include these files"
  echo "  2. Remove these files from the commit"
  echo "  3. Override with: git commit --no-verify (not recommended)"
  exit 1
fi

echo "✅ Side Effect Index = 0"

# Log metrics
COMMIT_SHA=$(git rev-parse HEAD 2>/dev/null || echo "pending")
mkdir -p .ai-metrics/commits

cat > .ai-metrics/commits/${COMMIT_SHA}.json << EOF
{
  "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "sideEffectIndex": $SEI,
  "filesInScope": $(echo "$SCOPE_FILES" | wc -l),
  "filesModified": $(echo "$CHANGED_FILES" | wc -l)
}
EOF

echo "✅ Pre-commit validation passed"
BASH_EOF

chmod +x .claude/hooks/pre-commit.sh

# Link to git hooks
ln -sf ../../.claude/hooks/pre-commit.sh .git/hooks/pre-commit
```

---

## Day 2-3: Create Your First MCP Tool Wrapper

### For React SaaS Projects

```bash
cat > servers/project-context/searchModules.ts << 'EOF'
import { callMCPTool } from './client.js';

interface SearchResult {
  query: string;
  results: string[];
  count: number;
}

/**
 * Search for modules/files in the project by keyword
 */
export async function searchModules(query: string): Promise<SearchResult> {
  return callMCPTool<SearchResult>('project_context__searchModules', {
    query
  });
}
EOF
```

### For Rust/C++ VST Projects

```bash
cat > servers/project-context/searchModules.ts << 'EOF'
import { callMCPTool } from './client.js';
import * as path from 'path';

interface SearchResult {
  query: string;
  results: string[];
  count: number;
}

/**
 * Search for Rust modules by keyword
 */
export async function searchModules(query: string): Promise<SearchResult> {
  const result = await callMCPTool<SearchResult>(
    'project_context__searchModules',
    { query }
  );

  // Filter for Rust files
  result.results = result.results.filter(f =>
    f.endsWith('.rs') || f.includes('Cargo.toml')
  );

  return result;
}
EOF
```

### Create MCP Client Wrapper

```bash
cat > servers/client.ts << 'EOF'
/**
 * Generic MCP tool caller
 * This is a placeholder - actual implementation depends on your MCP client setup
 */

export async function callMCPTool<T>(
  toolName: string,
  args: Record<string, any>
): Promise<T> {
  // In a real implementation, this would call the MCP server
  // For now, this is a stub for agent code generation

  console.error(`Calling MCP tool: ${toolName}`, args);

  // This will be replaced by actual MCP client in production
  throw new Error(`MCP tool calling not yet implemented: ${toolName}`);
}
EOF
```

---

## Day 4-5: First Feature with New Workflow

### Example: Add a Simple Feature

Let's add a "dark mode toggle" to a React app as a test feature.

#### Step 1: Define Scope

```bash
# Start Claude Code session
claude

# In Claude Code:
User: /scope dark-mode-toggle
```

**Agent will:**
1. Search for theme-related files
2. Ask you to confirm scope
3. Create `.agent-workspace/scope-manifest.json`

#### Step 2: Agent Generates Code Using MCP Tools

**Agent writes this orchestration code:**

```typescript
// Agent's code execution
import { searchModules } from './servers/project-context/searchModules';

// Discover relevant files
const themeFiles = await searchModules('theme');
console.log('Found theme files:', themeFiles);

// Implement dark mode toggle
// ... implementation code ...

// Save state for potential resume
import * as fs from 'fs/promises';
await fs.writeFile('.agent-workspace/state.json', JSON.stringify({
  phase: 'implementation',
  feature: 'dark-mode-toggle',
  progress: '80% complete',
  lastCheckpoint: new Date().toISOString()
}));
```

#### Step 3: Commit with Metrics

```bash
git add .
git commit -m "feat(ui): add dark mode toggle

Scope: dark-mode-toggle
Files modified: 3
SEI: 0
Tokens used: ~2,000"
```

---

## Day 6-7: Test Agent Handoff

### Setup for Kimi K2 (or Second Agent)

1. **In Agent A (Claude Local):**

```bash
# Create handoff note
cat > .agent-workspace/handoff.json << 'EOF'
{
  "from": "claude-local",
  "to": "kimi-k2",
  "timestamp": "2025-11-08T15:00:00Z",
  "feature": "dark-mode-toggle",
  "phase": "implementation",
  "progress": "80% complete - toggle works, need to persist preference",
  "blockers": [],
  "nextSteps": [
    "Add localStorage persistence for theme preference",
    "Test theme persistence across page reloads",
    "Update tests to cover persistence"
  ]
}
EOF

git add .agent-workspace/
git commit -m "wip(ui): handoff dark mode to kimi for persistence"
git push origin scope/dark-mode-toggle
```

2. **In Agent B (Kimi K2):**

```bash
# Pull the branch
git fetch origin
git checkout scope/dark-mode-toggle

# Resume from handoff
# Kimi reads .agent-workspace/handoff.json and continues
```

3. **Verify Handoff:**
   - Did Kimi understand the context?
   - Did Kimi continue from the right place?
   - Measure **Handoff Accuracy**: document what worked and what didn't

---

## Measuring Success: Week 1 Metrics

After completing the first feature, evaluate these metrics:

### 1. Token Usage

```bash
# Estimate traditional approach
TRADITIONAL_TOKENS=150000  # All tool definitions + results through context

# Measure actual usage (from Claude Code logs)
ACTUAL_TOKENS=2500  # Your actual usage

# Calculate savings
SAVINGS=$(echo "scale=2; (1 - $ACTUAL_TOKENS / $TRADITIONAL_TOKENS) * 100" | bc)
echo "Token savings: ${SAVINGS}%"
# Target: >95%
```

### 2. Side Effect Index

```bash
# Check commits
git log --oneline | while read commit; do
  SEI=$(jq -r '.sideEffectIndex' .ai-metrics/commits/${commit%% *}.json 2>/dev/null || echo "N/A")
  echo "$commit - SEI: $SEI"
done

# All should be 0
```

### 3. Scope Precision

```bash
# From last commit metrics
SCOPE_PRECISION=$(jq -r '.scopePrecision' .ai-metrics/commits/$(git rev-parse HEAD).json)
echo "Scope Precision: $SCOPE_PRECISION"
# Target: >0.90
```

---

## Common Issues and Solutions

### Issue 1: MCP Server Won't Start

**Symptoms:**
```
Error: Cannot find module '@modelcontextprotocol/sdk'
```

**Solution:**
```bash
npm install --save-dev @modelcontextprotocol/sdk tsx
```

### Issue 2: Pre-Commit Hook Not Running

**Symptoms:**
```
Commits succeed even with SEI > 0
```

**Solution:**
```bash
# Check if hook is executable
chmod +x .claude/hooks/pre-commit.sh

# Check if linked
ls -la .git/hooks/pre-commit
# Should point to ../../.claude/hooks/pre-commit.sh

# Relink if needed
ln -sf ../../.claude/hooks/pre-commit.sh .git/hooks/pre-commit
```

### Issue 3: Agent Doesn't Use MCP Tools

**Symptoms:**
```
Agent writes implementation without discovering tools
```

**Solution:**
- Update `claude.md` to emphasize tool discovery
- Add example showing tool import pattern
- Use `/scope` command to force structured approach

### Issue 4: Scope Manifest Missing

**Symptoms:**
```
Pre-commit hook fails: "No scope manifest found"
```

**Solution:**
```bash
# For feature commits, always run /scope first
# For non-feature commits (docs, config), commit without scope:
git commit --no-verify -m "docs: update README"

# Or create minimal scope manifest
cat > .agent-workspace/scope-manifest.json << 'EOF'
{
  "feature": "documentation-update",
  "modules": ["README.md"],
  "boundaries": {},
  "constraints": []
}
EOF
```

---

## Next Steps After Week 1

### Week 2: Add Evaluation Infrastructure

1. Create `servers/eval-runner/` MCP server
2. Write 3-5 evals for existing features
3. Integrate eval running into workflow
4. Measure eval pass rates

### Week 3: Optimize for Your Domain

**For React SaaS:**
- Add Supabase integration tools
- Create deployment constraint checkers
- Build UI component generator skill

**For Rust VST:**
- Add DSP safety checker
- Create audio buffer test harness
- Build parameter definition generator

### Week 4: Multi-Agent Production

1. Complete one feature using Claude → Kimi handoff
2. Document handoff friction points
3. Refine workspace state format
4. Measure cross-agent consistency

---

## Cheat Sheet: Essential Commands

### Daily Workflow

```bash
# Start new feature
/scope <feature-name>

# Check current state
cat .agent-workspace/state.json

# Run pre-commit validation manually
.claude/hooks/pre-commit.sh

# View metrics
cat .ai-metrics/commits/$(git rev-parse HEAD).json

# Prepare handoff
# (create .agent-workspace/handoff.json manually or via skill)

# Resume from handoff
# (Claude/Kimi auto-reads .agent-workspace/handoff.json)
```

### Debugging

```bash
# Check MCP server status
ps aux | grep tsx

# Test MCP tool manually
echo '{"method":"tools/call","params":{"name":"searchModules","arguments":{"query":"auth"}}}' | tsx servers/project-context/index.ts

# Validate scope manifest
jq . .agent-workspace/scope-manifest.json

# View decision log
cat .agent-workspace/decision-log.md
```

### Metrics

```bash
# Token usage trend
for commit in $(git log --oneline -n 10 | awk '{print $1}'); do
  tokens=$(jq -r '.tokenUsage // "N/A"' .ai-metrics/commits/${commit}.json 2>/dev/null)
  echo "$commit: $tokens tokens"
done

# SEI violations
jq -s 'map(select(.sideEffectIndex > 0))' .ai-metrics/commits/*.json
# Should be empty []
```

---

## Success Criteria

After 1 week, you should have:

- [ ] MCP server infrastructure running
- [ ] First feature completed with SEI = 0
- [ ] Token usage <5,000 per feature (vs 150,000+ traditional)
- [ ] Pre-commit hooks enforcing quality
- [ ] Agent handoff tested (even if to another Claude session)
- [ ] Metrics logged and analyzed

**If you've achieved these, you're ready to scale the workflow across your full development process.**

---

## Resources

- **Workflow Analysis**: See `WORKFLOW_ANALYSIS.md` for deep-dive
- **Anthropic MCP Docs**: https://docs.anthropic.com/mcp
- **Code Execution with MCP**: https://www.anthropic.com/engineering/code-execution-with-mcp
- **Claude Code Docs**: https://docs.claude.com/claude-code

---

**Version**: 1.0
**Last Updated**: 2025-11-08
