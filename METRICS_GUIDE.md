# Metrics Guide: Evaluative Framework for Agent Development

**Purpose**: Provide scientific, measurable criteria for evaluating agent-driven development workflow
**Audience**: Developers implementing the Claude Code workflow

---

## Overview

This workflow is grounded in **evaluative metrics**, not speculative claims. Every recommendation is tied to measurable outcomes with specific targets.

### Metric Categories

1. **Efficiency Metrics**: Token usage, time to completion
2. **Quality Metrics**: Side Effect Index, eval pass rate
3. **Context Metrics**: Context loading efficiency, handoff accuracy
4. **Velocity Metrics**: Features per week, iteration speed

---

## Core Metrics Definitions

### 1. Token Usage & Savings

#### **Token Savings Rate (TSR)**

**Definition**: Percentage reduction in token usage vs traditional MCP approach

**Formula**:
```
TSR = 1 - (Actual Tokens / Traditional Tokens)
```

**Measurement**:
```typescript
// Calculate traditional approach tokens
const traditionalTokens =
  (toolDefinitions.length * 150) +           // All tools loaded upfront
  (intermediateResults.totalChars * 0.25);   // Results through context

const actualTokens = executionLog.totalTokens;

const tsr = 1 - (actualTokens / traditionalTokens);
```

**Target**: >0.95 (95% savings)

**Interpretation**:
- `TSR = 0.98`: Excellent - 98% token reduction
- `TSR = 0.85`: Good - but may indicate inefficient tool discovery
- `TSR = 0.50`: Poor - not leveraging code execution properly

**Example Calculation**:
```bash
# Traditional approach for "add 2FA" feature:
# - 200 tool definitions × 150 tokens = 30,000 tokens
# - 10,000 char results × 0.25 = 2,500 tokens
# - Total: 32,500 tokens

# Actual usage with code execution:
# - 2,340 tokens

# TSR = 1 - (2,340 / 32,500) = 0.928 (92.8% savings)
```

---

### 2. Context Loading Efficiency (CLE)

**Definition**: Ratio of tools loaded on-demand vs total available tools

**Formula**:
```
CLE = (Tools Loaded On-Demand) / (Total Tools Available)
```

**Measurement**:
```typescript
// Count tools in servers/
const totalTools = await countFilesInDir('./servers/**/*.ts');

// Count imports in agent execution
const executionCode = await fs.readFile('.agent-workspace/last-execution.ts');
const importStatements = executionCode.match(/import .* from ['"]\.\/servers\//g);
const toolsLoaded = importStatements ? importStatements.length : 0;

const cle = toolsLoaded / totalTools;
```

**Target**: >0.85 (only load what you need)

**Interpretation**:
- `CLE = 0.15`: Excellent - loaded only 15% of available tools
- `CLE = 0.50`: Acceptable - loaded half of tools
- `CLE = 1.00`: Poor - loaded all tools (defeating purpose)

**Note**: Lower CLE is better (inverse metric)

---

### 3. Side Effect Index (SEI)

**Definition**: Number of files modified outside the defined scope

**Formula**:
```
SEI = Count(Modified Files NOT in Scope Manifest)
```

**Measurement**:
```bash
#!/bin/bash
# From pre-commit hook

SCOPE_FILES=$(jq -r '.modules[]' .agent-workspace/scope-manifest.json)
CHANGED_FILES=$(git diff --cached --name-only)

SEI=0
for file in $CHANGED_FILES; do
  if ! echo "$SCOPE_FILES" | grep -q "^$file$"; then
    SEI=$((SEI + 1))
  fi
done

echo "SEI: $SEI"
```

**Target**: 0 (hard requirement)

**Enforcement**: Pre-commit hook blocks if SEI > 0

**Interpretation**:
- `SEI = 0`: Perfect - all changes within scope
- `SEI > 0`: Blocked - scope drift detected

**Exceptions**:
- Documentation-only commits (may skip scope manifest)
- Configuration changes (create minimal scope manifest)

---

### 4. Scope Precision (SP)

**Definition**: How accurately the scope manifest predicted actual changes

**Formula**:
```
SP = (Files in Scope) / (Files Modified)

Where:
- Files in Scope = modules listed in scope-manifest.json
- Files Modified = actual files changed in commit
```

**Measurement**:
```typescript
const scopeManifest = JSON.parse(
  await fs.readFile('.agent-workspace/scope-manifest.json')
);
const scopeFiles = scopeManifest.modules;

const changedFiles = execSync('git diff --cached --name-only')
  .toString()
  .split('\n')
  .filter(f => f.length > 0);

const scopePrecision = scopeFiles.length / changedFiles.length;
```

**Target**: >0.90 (at least 90% accuracy)

**Interpretation**:
- `SP = 1.00`: Perfect prediction
- `SP = 0.95`: Excellent - very accurate scope
- `SP = 0.70`: Poor - scope too narrow or too broad

**Example**:
```json
// scope-manifest.json
{
  "modules": ["src/auth.ts", "src/auth.test.ts", "src/types.ts"]
}

// Actual commit changes: src/auth.ts, src/auth.test.ts, src/types.ts
// SP = 3 / 3 = 1.00 (perfect)

// Actual commit changes: src/auth.ts, src/auth.test.ts, src/types.ts, src/utils.ts
// SP = 3 / 4 = 0.75 (missed src/utils.ts in scope)
```

---

### 5. Eval Pass Rate (EPR)

**Definition**: Percentage of executable specifications (evals) passing

**Formula**:
```
EPR = (Passing Evals) / (Total Evals)
```

**Measurement**:
```typescript
// From eval runner
const results = await runEvals({ pattern: scope.feature });

const epr = results.passed / results.total;
```

**Targets**:
- **Phase 2 (Generate Specs)**: 0% (expected - failing specs)
- **Phase 3 (Implementation)**: Progressive 0% → 100%
- **Phase 4 (Pre-Commit)**: 100% (hard requirement)

**Interpretation**:
- `EPR = 0%` at start: Good - specs are challenging
- `EPR = 50%` mid-implementation: On track
- `EPR = 100%` at commit: Required - all specs met

---

### 6. Agent Handoff Accuracy (AHA)

**Definition**: How well context is preserved during agent transitions

**Formula**:
```
AHA = (Context Items Correctly Restored) / (Total Context Items)
```

**Measurement**:
```typescript
// Checklist for receiving agent
const handoff = JSON.parse(await fs.readFile('.agent-workspace/handoff.json'));

const checks = {
  scopeManifestExists: await fs.exists('.agent-workspace/scope-manifest.json'),
  featureMatches: handoff.feature === scopeManifest.feature,
  phaseDocumented: handoff.phase !== undefined,
  progressDocumented: handoff.progress !== undefined,
  blockersListed: handoff.blockers.length >= 0,
  nextStepsListed: handoff.nextSteps.length > 0
};

const passedChecks = Object.values(checks).filter(v => v).length;
const aha = passedChecks / Object.keys(checks).length;
```

**Target**: >0.90 (90% context preservation)

**Interpretation**:
- `AHA = 1.00`: Perfect handoff - all context restored
- `AHA = 0.85`: Good - minor context loss
- `AHA = 0.50`: Poor - significant rework needed

---

## Velocity Metrics

### 7. Time to First Commit (TTFC)

**Definition**: Time from feature start to first commit

**Measurement**:
```bash
# Log start time in scope manifest
{
  "feature": "user-auth-2fa",
  "startTime": "2025-11-08T10:00:00Z"
}

# Calculate on commit
COMMIT_TIME=$(git log -1 --format=%cI)
START_TIME=$(jq -r '.startTime' .agent-workspace/scope-manifest.json)

TTFC_SECONDS=$(( $(date -d "$COMMIT_TIME" +%s) - $(date -d "$START_TIME" +%s) ))
TTFC_MINUTES=$(( TTFC_SECONDS / 60 ))

echo "Time to First Commit: ${TTFC_MINUTES} minutes"
```

**Target**: <60 minutes for small features, <240 minutes for medium features

**Baseline Comparison**:
- Traditional development: 120-240 minutes
- Vibe coding: 60-180 minutes (high error rate)
- Code execution workflow: 30-90 minutes (with evaluations)

---

### 8. Features Per Week (FPW)

**Definition**: Number of features (with SEI=0, EPR=100%) completed per week

**Measurement**:
```bash
# Count commits with feature prefix in last 7 days
FEATURES=$(git log --since="7 days ago" --oneline | grep -c '^[a-f0-9]* feat')

echo "Features Per Week: $FEATURES"
```

**Target**: Depends on feature complexity
- Small features: 10-15 per week
- Medium features: 3-5 per week
- Large features: 1-2 per week

---

## Metrics Tracking System

### Automated Tracking

#### Commit-Level Metrics

Every commit should log metrics to `.ai-metrics/commits/{sha}.json`:

```json
{
  "commit": "abc123def456",
  "timestamp": "2025-11-08T14:30:00Z",
  "feature": "user-auth-2fa",
  "metrics": {
    "sideEffectIndex": 0,
    "scopePrecision": 0.95,
    "tokenUsage": 2340,
    "tokenUsageTraditional": 150000,
    "tokenSavingsRate": 0.984,
    "evalPassRate": 1.0,
    "timeToFirstCommit": 45
  }
}
```

#### Daily Aggregates

Aggregate to `.ai-metrics/daily.json`:

```json
{
  "date": "2025-11-08",
  "commits": 12,
  "features": 4,
  "aggregates": {
    "avgTokenSavingsRate": 0.96,
    "avgScopePrecision": 0.91,
    "avgContextLoadingEfficiency": 0.89,
    "totalSEIViolations": 0,
    "avgTimeToFirstCommit": 52
  }
}
```

---

### Metrics Dashboard Script

```bash
cat > scripts/metrics-dashboard.sh << 'BASH_EOF'
#!/bin/bash
# Generate metrics dashboard

echo "=== Agent Development Metrics Dashboard ==="
echo "Date: $(date +%Y-%m-%d)"
echo ""

# Token Savings Rate
AVG_TSR=$(jq -s 'map(.metrics.tokenSavingsRate) | add / length' .ai-metrics/commits/*.json)
echo "Token Savings Rate: $(printf '%.1f%%' $(echo "$AVG_TSR * 100" | bc))"
echo "  Target: >95%"

# Side Effect Index
SEI_VIOLATIONS=$(jq -s 'map(select(.metrics.sideEffectIndex > 0)) | length' .ai-metrics/commits/*.json)
echo ""
echo "Side Effect Index Violations: $SEI_VIOLATIONS"
echo "  Target: 0"

# Scope Precision
AVG_SP=$(jq -s 'map(.metrics.scopePrecision) | add / length' .ai-metrics/commits/*.json)
echo ""
echo "Scope Precision: $(printf '%.1f%%' $(echo "$AVG_SP * 100" | bc))"
echo "  Target: >90%"

# Eval Pass Rate
AVG_EPR=$(jq -s 'map(.metrics.evalPassRate) | add / length' .ai-metrics/commits/*.json)
echo ""
echo "Eval Pass Rate: $(printf '%.1f%%' $(echo "$AVG_EPR * 100" | bc))"
echo "  Target: 100% at commit"

# Time to First Commit
AVG_TTFC=$(jq -s 'map(.metrics.timeToFirstCommit) | add / length' .ai-metrics/commits/*.json)
echo ""
echo "Avg Time to First Commit: ${AVG_TTFC} minutes"
echo "  Target: <60 min (small features)"

# Features Per Week
FEATURES_WEEK=$(git log --since="7 days ago" --oneline | grep -c '^[a-f0-9]* feat')
echo ""
echo "Features This Week: $FEATURES_WEEK"
echo "  Target: 3-15 (depends on complexity)"

echo ""
echo "=== End Dashboard ==="
BASH_EOF

chmod +x scripts/metrics-dashboard.sh
```

**Usage**:
```bash
./scripts/metrics-dashboard.sh
```

**Expected Output**:
```
=== Agent Development Metrics Dashboard ===
Date: 2025-11-08

Token Savings Rate: 96.2%
  Target: >95%

Side Effect Index Violations: 0
  Target: 0

Scope Precision: 91.3%
  Target: >90%

Eval Pass Rate: 100.0%
  Target: 100% at commit

Avg Time to First Commit: 48 minutes
  Target: <60 min (small features)

Features This Week: 7
  Target: 3-15 (depends on complexity)

=== End Dashboard ===
```

---

## CI/CD Metric Gates

### GitHub Actions Example

```yaml
# .github/workflows/metric-gates.yml
name: Metric Quality Gates

on:
  push:
    branches: ['scope/**']

jobs:
  validate-metrics:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Extract Commit Metrics
        id: metrics
        run: |
          COMMIT_SHA=$(git rev-parse HEAD)
          METRICS_FILE=".ai-metrics/commits/${COMMIT_SHA}.json"

          if [ ! -f "$METRICS_FILE" ]; then
            echo "No metrics file found for commit"
            exit 1
          fi

          SEI=$(jq -r '.metrics.sideEffectIndex' $METRICS_FILE)
          EPR=$(jq -r '.metrics.evalPassRate' $METRICS_FILE)
          SP=$(jq -r '.metrics.scopePrecision' $METRICS_FILE)

          echo "sei=$SEI" >> $GITHUB_OUTPUT
          echo "epr=$EPR" >> $GITHUB_OUTPUT
          echo "sp=$SP" >> $GITHUB_OUTPUT

      - name: Validate SEI
        run: |
          if [ "${{ steps.metrics.outputs.sei }}" -gt 0 ]; then
            echo "❌ Side Effect Index must be 0"
            exit 1
          fi
          echo "✅ SEI = 0"

      - name: Validate EPR
        run: |
          if (( $(echo "${{ steps.metrics.outputs.epr }} < 1.0" | bc -l) )); then
            echo "❌ Eval Pass Rate must be 100%"
            exit 1
          fi
          echo "✅ EPR = 100%"

      - name: Validate Scope Precision
        run: |
          if (( $(echo "${{ steps.metrics.outputs.sp }} < 0.90" | bc -l) )); then
            echo "⚠️  Scope Precision below 90% target"
            # Warning only, don't block
          fi
          echo "✅ Scope Precision acceptable"
```

---

## Metric Interpretation Guide

### Scenario 1: High Token Usage

**Symptoms**:
- TSR < 0.80 (less than 80% savings)
- CLE > 0.50 (loading >50% of tools)

**Diagnosis**:
- Agent not using code execution effectively
- Loading too many tools upfront
- Not filtering results before returning to context

**Solutions**:
1. Review agent's code execution patterns
2. Ensure tools are imported on-demand, not pre-loaded
3. Add result filtering in MCP tool wrappers
4. Use progressive disclosure (search tools with detail levels)

---

### Scenario 2: Scope Drift

**Symptoms**:
- SEI > 0 (files outside scope modified)
- SP < 0.80 (scope precision <80%)

**Diagnosis**:
- Initial scope definition too narrow
- Agent discovered additional dependencies during implementation
- Lack of upfront dependency analysis

**Solutions**:
1. Improve scope definition phase - use dependency analyzers
2. Update scope manifest during implementation (document why)
3. Use git-semantics MCP server to detect downstream impacts

---

### Scenario 3: Poor Handoff Quality

**Symptoms**:
- AHA < 0.80 (handoff accuracy <80%)
- Receiving agent asks clarifying questions
- Context rework required

**Diagnosis**:
- Incomplete handoff notes
- Workspace state not properly serialized
- Different agent interpretation of workspace format

**Solutions**:
1. Standardize handoff.json schema
2. Add validation script for handoff format
3. Include concrete examples in handoff notes
4. Test handoff with same agent type first (Claude → Claude)

---

## Summary: Metric Targets at a Glance

| Metric | Symbol | Target | Hard Gate? |
|--------|--------|--------|------------|
| Token Savings Rate | TSR | >0.95 | No |
| Context Loading Efficiency | CLE | <0.30 | No |
| Side Effect Index | SEI | 0 | **Yes** |
| Scope Precision | SP | >0.90 | No |
| Eval Pass Rate | EPR | 1.0 | **Yes** |
| Agent Handoff Accuracy | AHA | >0.90 | No |
| Time to First Commit | TTFC | <60 min | No |
| Features Per Week | FPW | 3-15 | No |

**Hard Gates** = CI/CD blocks merge if not met
**Soft Targets** = Tracked for improvement, but don't block

---

## Continuous Improvement

### Weekly Review

Every Friday, run:

```bash
./scripts/metrics-dashboard.sh > .ai-metrics/weekly-$(date +%Y-%m-%d).txt
```

Review:
1. Which metrics are below target?
2. Which features had highest token usage?
3. Were there any SEI violations? (should be 0)
4. How accurate were scope predictions?

### Monthly Trends

Track month-over-month:

```bash
# Compare monthly averages
for month in $(seq -3 0); do
  DATE=$(date -d "$month months ago" +%Y-%m)
  AVG_TSR=$(jq -s --arg month "$DATE" \
    'map(select(.timestamp | startswith($month))) | map(.metrics.tokenSavingsRate) | add / length' \
    .ai-metrics/commits/*.json)
  echo "$DATE: TSR = $AVG_TSR"
done
```

**Look for**:
- Improving token efficiency (TSR trending up)
- Faster feature completion (TTFC trending down)
- More accurate scoping (SP trending up)

---

## Conclusion

These metrics transform agent development from "feels faster" to **measurably better**:

- **95%+ token savings** = quantifiable cost reduction
- **SEI = 0** = eliminates regression risk
- **100% eval pass rate** = enforces quality
- **>90% scope precision** = predictable planning

Use this framework to **continuously improve** your workflow, not just claim it works.

---

**Version**: 1.0
**Last Updated**: 2025-11-08
