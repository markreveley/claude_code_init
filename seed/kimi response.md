# **Holistic Agent-Native Development System Proposal**

## **Executive Summary**

A deterministic, multi-agent development workflow that externalizes all context into executable MCP servers, achieving 5-10x token reduction while enforcing zero side-effect commits through evaluative metrics. The system treats AI agents as ephemeral code orchestrators, not context containers, enabling seamless handoffs between Claude (local/cloud) and Kimi K2 via Git protocol.

---

## **Core Architecture**

### **1. MCP Server Ecosystem (The Backbone)**
Deploy four specialized servers that replace prompt-based context loading:

| Server | Responsibility | Exposed Tools |
|--------|----------------|---------------|
| **`project-context`** | State management & ontology | `getScope()`, `searchModules()`, `validateBoundary()` |
| **`eval-runner`** | Executable specifications | `runEvals()`, `checkRegression()`, `measureSEI()` |
| **`git-semantics`** | AST-aware version control | `getDiff()`, `findDownstream()`, `detectAPIChanges()` |
| **`rust-dsp-safety`** | Real-time audio verification | `checkAllocations()`, `validateLatency()` (VST only) |

**Configuration** (`claude.md`):
```yaml
mcpServers:
  project-context:
    command: "tsx .ai-context/mcp-server/main.ts"
  eval-runner:
    command: "node tests/evals/mcp-server.js"
```

---

### **2. Executable Context Layers (File → Code)**
Convert static markdown into importable TypeScript modules:

```
.ai-context/executors/
├── ontology.ts           // `export function getModule(module: string)`
├── contracts.ts          // `export function getInterfaces()`
└── safety-invariants.ts  // VST: `export function getDSPLimits()`
```

**Agent Usage Pattern**:
```typescript
// Agent discovers tools via filesystem, then runs:
import { getModuleOntology } from './servers/project-context';

const scope = await getModuleOntology('user-auth-2fa');
// ~200 tokens loaded on-demand vs 5,000+ static prompt
```

---

### **3. Workspace Persistence (Context Survivability)**
Create `.agent-workspace/` (`.gitignored`) for state that survives reboots:

```
.agent-workspace/
├── state.json            // `{"feature": "...", "step": "implementation"}`
├── decision-log.md       // Append-only agent reasoning
├── intermediate-data/    // Large payloads (10k rows, build artifacts)
└── resume.ts             // Auto-generated: `export function resume()`
```

**Reboot Ritual**:
```bash
# 1. Agent terminated (SIGTERM)
pkill -f claude-code

# 2. New agent auto-executes on launch:
claude --execute ".agent-workspace/resume.ts"
# Instantly hydrates without LLM context load
```

---

## **Project-Specific Implementations**

### **SaaS/React (Lovable/Supabase)**
**Ontology Layer**: Include deployment constraints
```typescript
// .ai-context/executors/deployment.ts
export const deploymentConstraints = {
  bundleSizeKB: 500,
  supabaseSync: {
    rlPolicies: 'mustMirrorFrontend',
    edgeFunctions: 'noColdStart>2s'
  }
};
```

**Eval Runner**: Browser + Supabase local dev
```typescript
// tests/evals/mcp-server.js
export async function runEvals(scope: string) {
  const browser = await puppeteer.launch();
  const supabase = createClient('http://localhost:54321');
  // Execute evals in sandbox, return only summary to LLM
  return {passed: 12, failed: 0, bundleDeltaKB: +3};
}
```

---

### **VST/CLAP Plugins (Rust/C++)**
**Safety Layer**: Hardware-enforced guarantees
```typescript
// servers/rust-dsp-safety/main.ts
export async function checkAllocations(functionName: string) {
  // Runs in Firecracker microVM with real-time thread
  const report = await compileAndProfile(`
    #[no_mangle] pub extern fn test() {
      ${getFunctionCode(functionName)}
    }
  `);
  return {
    heapAllocations: 0,  // Must be 0 for DSP thread
    maxLatencyMS: 0.08   // <5ms budget
  };
}
```

**Evals**: Cross-compile + run in sandbox
```typescript
// tests/evals/dsp-safety.eval.rs
#[eval]
fn test_voice_allocation() {
  let plugin = compile_vst_plugin();
  let results = eval_realtime(|| plugin.process_block());
  assert_eq!(results.allocations, 0); // Hard constraint
}
```

---

## **Development Cycle: The 6-Phase Transaction**

Each feature is a **self-contained transaction** with evaluative checkpoints:

```bash
# Phase 1: Scope Definition
claude --execute "skills/define-scope.ts --feature=user-auth-2fa"
# → Generates .git/scopes/user-auth-2fa/manifest.json

# Phase 2: Executable Specification
claude --execute "evals.generateFailingSpecs(scope)"
# → Creates tests/evals/user-auth-2fa.eval.ts (expect 0% pass)

# Phase 3: Implementation (Code Execution Mode)
# Agent writes orchestrator file:
# .agent-workspace/orchestrate.ts
import { implementFeature } from './skills/compiled/implement';
await implementFeature(scope, {maxTokens: 2000});

# Phase 4: Pre-Commit Validation
claude --execute ".claude-hooks/pre-commit.ts"
# → Calculates Side Effect Index (SEI); aborts if SEI > 0

# Phase 5: Ontology Sync
claude --execute "skills/sync-ontology.ts"
# → Updates .ai-context/executors/ontology.ts

# Phase 6: Commit & Terminate
git commit -m "feat(auth): 2FA setup"
# Post-commit hook writes state to .agent-workspace/state.json
pkill -f claude-code  # Context cleared
```

---

## **Multi-Agent Orchestration (Git as State Machine)**

### **Handoff Protocol: Claude Cloud → Kimi K2**

```bash
# Claude Cloud host:
git checkout scope/user-auth-2fa
git commit -m "..." --notes=ai-context
git push origin scope/user-auth-2fa

# Kimi K2 host:
git fetch origin
git checkout -b kimik2-optimize origin/scope/user-auth-2fa
git notes --ref=ai-context show HEAD > .agent-workspace/incoming.json

# Kimi auto-executes resume script:
claude --execute ".agent-workspace/resume.ts"
# Reads incoming.json, restores state, continues work
```

**Branch Naming**:
```
scope/{feature-name}
└── {agent}-{sequence}-{step}
    e.g., claudecloud-02-refactor, kimik2-03-optimize
```

---

## **Evaluative Metrics & Enforcement**

Track these in `.ai-metrics/daily.json` (CI-gated):

| Metric | Target | Failure Action |
|--------|--------|----------------|
| **Context Loading Efficiency** | >0.85 | Refactor layers |
| **Scope Precision** | >0.90 | Tighten boundaries |
| **Side Effect Index (SEI)** | 0 | Block commit |
| **Ontology Freshness** | <1hr | Auto-sync |
| **Agent Handoff Accuracy** | >0.90 | Improve workspace state |
| **Safety Violation Rate** | 0 | Block deploy (VST) |

**CI Gate** (`.github/workflows/agent-metrics.yml`):
```yaml
- run: node scripts/aggregate-metrics.js
- run: |
    if (( $(jq '.scopePrecision' .ai-metrics/latest.json) < 0.85 )); then
      echo "Scope precision below threshold" && exit 1
    fi
```

---

## **Security & Sandboxing**

### **SaaS/React**: Docker sandbox
```yaml
# .ai-context/sandbox.yml
image: node:20-alpine
mounts: [.agent-workspace, skills/compiled]
network: host  # Access Supabase local
maxMemory: 2GB
```

### **VST/Rust**: Firecracker microVM
```yaml
# .ai-context/sandbox-firecracker.yml
kernel: vmlinux-5.10
rootfs: rust-runtime.ext4
cpu: 2  # Pin cores for latency testing
devices: [audio-interface-sim]  # For DSP testing
network: none  # Reproducible builds only
```

---

## **Immediate Implementation Plan**

### **Week 1: MCP Foundation**
1. Create `./servers/project-context/main.ts` (convert `01-ontology.md`)
2. Implement `callMCPTool` wrapper
3. Test: `claude --execute "import { getModuleOntology } from './servers/project-context'; console.log(await getModuleOntology('auth'))"`
4. Verify token usage: target <500 tokens for context load

### **Week 2: Workspace Persistence**
1. Initialize `.agent-workspace/` directory
2. Create `resume.ts` generator: `skills/generate-resume.ts`
3. Test reboot ritual: Start agent, execute work, `pkill`, restart, verify recovery
4. Measure **Context Survivability**: >0.95

### **Week 3: Eval Runner MCP**
1. Convert `tests/evals/` to MCP server
2. Implement `evals.run(scope)` tool
3. Run one full feature cycle; measure **Scope Precision** and **SEI**
4. Enforce SEI=0 via pre-commit hook

### **Week 4: Multi-Agent Handoff**
1. Set up Kimi K2 with same MCP servers
2. Execute handoff: Claude Cloud → Kimi K2
3. Measure **Agent Handoff Accuracy**: target >0.90
4. Document agent-specific tool adapters (Kimi uses different MCP schema)

---

## **Expected Outcomes**

- **Token Efficiency**: 5-10x reduction (15k → 2k per feature)
- **Development Speed**: 2-3x faster (no context re-loading, parallel evals)
- **Safety**: Zero production regressions (SEI enforcement)
- **Agent Flexibility**: Handoffs between Claude/Kimi with <5min overhead
- **Maintainability**: New agents onboard by exploring `./servers/` filesystem

---

## **Next Command to Execute**

```bash
# Create the foundational MCP server
mkdir -p servers/project-context
cat > servers/project-context/main.ts << 'EOF'
import { Server } from '@modelcontextprotocol/sdk/server/index.js';

const server = new Server({ name: 'project-context', version: '1.0.0' });
server.setRequestHandler('tools/call', async (req) => {
  const { name, arguments: args } = req.params;
  if (name === 'getModuleOntology') {
    return { content: [{ type: 'text', text: JSON.stringify(loadOntology(args.module)) }] };
  }
});
server.listen(9000);
EOF

# Launch Claude Code with this prompt:
claude --execute "Implement the project-context MCP server and convert .ai-context/layers/01-ontology.md to a callable tool. Measure token usage before/after."
```
