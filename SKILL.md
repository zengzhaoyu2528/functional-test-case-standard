---
name: functional-test-case-design
description: Generate and evaluate functional test cases following standardized quality dimensions. Use when creating test cases, reviewing test case documents, analyzing test case quality, scoring test cases, or when the user mentions test case templates, test case evaluation, test case standards, or test case quality assessment. Outputs Markdown documents and XMind-importable outlines with timestamp-based version management.
---

# Functional Test Case Design

## Overview

This skill provides standardized guidelines for writing high-quality functional test cases and an 8-dimension evaluation framework for assessing test case quality.

**Core Features**:
- Standardized test case design with 15+ design methods
- 8-dimension quality evaluation framework with scoring
- Deep requirement analysis using 5 analysis methods
- Dual output modes: Markdown document (default) and XMind-importable outline
- Two export dimensions: Review dimension and Execution dimension
- Timestamp-based version management for traceability

## Requirement Analysis Methodology

Before designing test cases, analyze the requirement to extract all test details. Apply the 5 methods proportionally to the requirement size: use all of them for complex or large requirements; for small features, at minimum apply Sentence-by-Sentence Analysis plus boundary consideration.

| # | Method | What it extracts |
|---|--------|------------------|
| 1 | Sentence-by-Sentence Analysis | Condition / action / state / data words in each sentence -> verification items |
| 2 | Business Process Analysis | Process nodes, decision branches, exception exits, parallel flows -> test scenarios |
| 3 | Data Flow Analysis | Data acquisition / processing / storage / display points -> verification items |
| 4 | State Transition Analysis | States, transition conditions, valid / invalid / self transitions -> test cases |
| 5 | User Scenario Analysis | Role x normal / exception / extreme scenario combinations -> test cases |

For the full methodology (word classes, modeling steps, worked examples), see [reference.md](reference.md) sections: Requirement Analysis Methodology, Deep Requirement Analysis Examples.

### Requirement Analysis Workflow

1. **Read requirement document** thoroughly (do not skip any section)
2. **Apply the analysis methods** (all 5 for complex requirements; a scaled subset for small features)
3. **Organize results** into:
   - Functional module inventory
   - Business rule inventory
   - Exception scenario inventory
   - Test data inventory
4. **Map to test cases** using design methods from the Test Design Methodology section

## Output Format Selection

### Format Mode

| Format | Trigger | Description |
|--------|---------|-------------|
| **Markdown** (default) | User does not specify format | Generate a standard Markdown test case document |
| **XMind-Importable Outline** | User explicitly requests "mindmap format", "XMind format", or "both md and xmind" | Additionally generate a Markdown outline structured for XMind's Markdown import, for visual review |

This skill does not produce binary `.xmind` files. When XMind output is requested, generate the outline file and tell the user to load it via XMind's Markdown import feature.

### Export Dimension

| Dimension | Use Case | Structure | When to Use |
|-----------|----------|-----------|-------------|
| **Review Dimension** (default) | Quality evaluation, peer review, requirement coverage analysis | Organized by: Module -> Feature -> Test Point -> Verification Items (focus on completeness and coverage) | When stakeholders need to review test case coverage, during requirement review meetings, for quality audits |
| **Execution Dimension** | Test execution, automation, step-by-step testing | Organized by: Module -> Test Case -> Steps -> Expected Results (focus on executability and traceability) | When testers execute test cases, for automation script generation, during test execution phase |

### User Selection Guide

Defaults: **Markdown format** with **Review dimension**. Proceed directly with these defaults; do not ask the user first. Only ask when the user's request is ambiguous or conflicts with the defaults, with at most two questions:

1. "Which output format do you prefer? (Markdown only / Markdown + XMind-importable outline)"
2. "Which export dimension? (Review dimension for coverage analysis / Execution dimension for test execution)"

For the outline structure of both dimensions, see [reference.md](reference.md) section: XMind Format Specification.

## Version Management

Every test case generation creates a versioned file to enable traceability and historical comparison.

**File Naming Convention**:

```
{requirement-name}-v{yyyyMMdd_HHmmss}.md
{requirement-name}-v{yyyyMMdd_HHmmss}-xmind-outline.md   (only when the outline is requested)
```

**Timestamp Format**:
- Format: `yyyyMMdd_HHmmss` (YearMonthDay_HourMinuteSecond). The year is included so versions sort correctly across year boundaries.
- Example: `20260318_143052` means March 18, 2026, 14:30:52

**Example**:
- Requirement: "User Registration Enhancement"
- Generated files:
  - `user-registration-enhancement-v20260318_143052.md`
  - `user-registration-enhancement-v20260318_143052-xmind-outline.md` (only when the outline is requested)

**Version Management Benefits**:
- All historical versions are preserved
- Easy comparison between different generations
- Trace test case evolution over time
- Support rollback to previous versions if needed

**Version Comparison**:
When the user requests comparison between versions:
1. List all available versions with timestamps
2. Show differences in: test case count, coverage changes, priority adjustments
3. Highlight added/modified/removed test cases

For directory layout, helper scripts, and Git integration, see [reference.md](reference.md) section: Version Management.

## Design Principles

### Functional Item as Unit
Design test cases by functional item. Group related functional points by business or operation type into "functional items" — each item contains one or more similar functional points. For a given functional item, input a specific set of data or operation sequence, and verify the unique output result for each functional point within that item.

### Core Principles
1. **Operation Granularity**: Each case focuses on one group of similar functional items. Steps must be clear and the target explicit.
2. **Input-Output One-to-One Mapping**: Define a unique input set for the functional item, and strictly verify the corresponding output result. Ensure both test coverage and result judgment are unambiguous.
3. **Clear Boundaries**: Functional item boundaries are well-defined. Do not cross-item test. Avoid redundancy and duplicate operations.
4. **Case Independence**: Design each case to be self-contained with no inter-case dependencies. Clear boundaries between functional items minimize redundancy and maximize maintainability.

## Layered Testing Strategy (Test Pyramid)

Understand test layering to avoid over-reliance on a single test type. The pyramid guides resource allocation and test design focus for functional testing.

```
        /\
       /  \     E2E Tests (fewer, slower, high maintenance)
      /----\    ————————————————————————————————————————
     /      \   API / Integration Tests (moderate count, faster)
    /--------\  ————————————————————————————————————————
   /          \ Unit / Component Tests (most, fastest, cheapest)
  /------------\
```

| Layer | Scope | Speed | Maintenance | When to Design Cases Here |
|-------|-------|-------|------------|---------------------------|
| **Unit** | Single function/class | <100ms | Low | Complex business logic, calculation rules, state machines |
| **Integration** | Module interactions | <1s | Medium | Database operations, message queues, third-party service calls |
| **API** | Interface contracts | <1s | Medium | Parameter validation, response structure, error codes, auth |
| **E2E** | Full user workflow | Seconds~minutes | High | Cross-module business flows, user-facing critical paths |

**Guidelines**:
- Push tests as low in the pyramid as possible.
- E2E cases should cover only cross-module critical paths and user journeys.
- API cases should validate all parameter combinations and error responses.
- Unit tests should cover all branches and boundary conditions of business logic.

## Test Case Granularity

Default adoption: **Level 2 granularity**.

| Level | Definition | Characteristics | When to Use |
|-------|-----------|-----------------|-------------|
| **Level 1** | Validates a single, independent, indivisible functional point. The smallest functional verification unit with clear input and expected output. | Finest granularity; each case tests one boundary or rule. | When boundary values and independent rules need precise isolation. |
| **Level 2 (Default)** | Groups and merges multiple Level-1 points of the same type or related functional points into a small category. | Integrates similar points for systematic organization; easier management and maintenance. | **Default choice** for functional test cases. Balances coverage and maintainability. |
| **Level 3** | Further integrates Level-2 cases of the same type or business relation into a large category. | Broader business scenario focus; higher-level test perspective; lower maintenance cost. | When a high-level overview of module coverage is needed. |

For detailed granularity examples and the selection guide, see [reference.md](reference.md) section: Granularity Examples.

## Naming Convention

**Unified format**: **[Module][Platform] Feature - Condition - Validation Point**

- **Module**: The business module name (e.g., User Management, Order Processing)
- **Platform**: WEB / APP / H5 / API
- **Feature**: The functional item under test
- **Condition**: The specific input condition or rule
- **Validation Point**: The verification point or operation being tested

**Naming principles**:
- Use the functional item's input condition as the naming description. Keep it concise.
- Specific inputs should be included; expected results are optional to avoid overly long names.
- Avoid vague words like "verify" or "test".

**Examples**:
- `[Feedback][APP] Feedback Creation - Content - Length Validation`
- `[Promotion][WEB] Red Packet Campaign - Manual Stop - Impact Validation`
- `[OOH Management][WEB] OOH File Import - Template - Sales Region Required Field`

## Case ID

**Format**: `primary_module_secondary_module_sequence_number`

- Example: `user_reg_001`, `order_create_014`, `product_import_005`
- Must be unique within the project
- Should reflect module hierarchy for easy location
- Data-driven sub-cases append a lowercase letter suffix to the base ID: `calc_discount_001a`, `calc_discount_001b`

## Required Fields

| Field | Required | Description |
|-------|----------|-------------|
| Case Name | Yes | Follow naming convention; concise input-condition-based description |
| Case ID | Yes | `primary_module_secondary_module_sequence_number` |
| Precondition | No | Prerequisites, specific inputs, and materials needed for the test |
| Test Steps | Yes | Clear, executable operation steps with specific UI elements |
| Expected Result | Yes | Unique, clear output result for the functional item, including state changes |
| Case Type | Yes | Functional / Smoke / Main-Flow / Single-API / API-Flow |
| Priority | Yes | P0(blocking/high) / P1(core/medium) / P2(normal/low) |
| Project | Yes | The project this case belongs to |
| Version | Yes | The version this case belongs to |
| Module | Yes | The module this case belongs to |
| Postcondition | No | Impact scope; fill when requirements change |

## Case Type Definitions

| Type | Description |
|------|-------------|
| **Functional Test Case** | Precisely designed for specific functional points with clear input and output. Example: verify username length limits, covering max, min, and empty boundary cases. |
| **Smoke Test Case** | Selected P0 cases from the test suite. Quickly validates whether critical main functions are available to determine if deeper testing can proceed. |
| **Main-Flow Business Case** | Designed according to business processes, covering the full lifecycle from start to end. Example: User A creates an order -> B processes it -> C approves -> D completes payment. |
| **Single-API Case** | Validates interface input parameters: required fields, empty values, wrong types, length overflow, etc. |
| **API Business Flow Case** | Uses interface operations to flow through the entire business process from start to end, validating business process integrity. |

## Test Design Methodology

Design methods are categorized into 5 groups. Select methods based on the functional item's characteristics.

### 1. Input Domain Methods
- **Equivalence Class Partitioning**: Divide input domain into valid and invalid equivalence classes. Test one representative from each class.
- **Boundary Value Analysis**: Test values at boundaries (min, max, min-1, max+1, typical values, empty/null).

**Best for**: Form fields, numeric ranges, length limits, date ranges, enum values.

### 2. Combination Methods
- **Decision Table**: Use when multiple conditions interact to produce different actions. List all condition combinations.
- **Cause-Effect Graphing**: Map causes to effects with constraint relationships (AND, OR, NOT, M, O, R, I).
- **Orthogonal Testing**: Use orthogonal arrays to reduce N-dimensional combination explosion to representative subsets.
- **Pairwise Testing**: Test all possible pairs of parameter values (Pairwise / n-wise).

**Best for**: Multi-field forms, configuration combinations, filter combinations, permission matrices.

### 3. Flow & State Methods
- **Scenario-Based Testing**: Design test scenarios based on business processes (normal flow, alternative flows, exception flows).
- **State Transition Testing**: Model system as a finite state machine. Test all valid transitions, invalid transitions, and self-transitions.
- **Business Process Diagram Method**: Derive test paths from business process diagrams (BPMN).

**Best for**: Approval workflows, order lifecycles, stateful entities, multi-step operations.

### 4. Experience-Based Methods
- **Error Guessing**: Based on past defect data and experience, predict likely failure points and design targeted test cases.

**Best for**: Complex legacy systems, areas with high historical defect density, regression testing of fixed defects.

### 5. Modern Methods
- **Risk-Based Testing**: Assign risk score = Impact × Probability. Prioritize test effort by risk. Use FMEA for systematic analysis.
- **Data-Driven Testing**: Separate test logic from test data. Store data in CSV/Excel/DB. Same case runs with multiple data sets.
- **Keyword-Driven Testing**: Abstract operations as reusable keywords (e.g., "Login", "Search", "Verify").
- **Model-Based Testing**: Generate tests from state machines, decision trees, or AI models.
- **Fuzzing**: Design test cases using random, malformed, or unexpected inputs as test data to cover edge cases.
- **Property-Based Testing**: Design invariant properties (e.g., "sorting output must be ordered") and generate test data to verify them.

**Best for**: Regression test case design, complex stateful system test design.

### Method Selection Guide

| Functional Item Characteristic | Recommended Methods |
|-------------------------------|--------------------|
| Input forms with multiple fields | Equivalence class + Boundary value + Decision table |
| Business workflows with approvals | Scenario + State transition + Error guessing |
| Configuration / permission matrix | Pairwise + Decision table |
| API parameter validation | Boundary value + Equivalence class + Error guessing |
| Complex calculation logic | Equivalence class + Boundary value + Property testing |
| Unknown / new features | Risk-based testing + Error guessing |

## Field Rules

### Precondition
- Not required if none. Only fill when prerequisites are necessary.
- Must include: account role, permissions, system data state, or specific test data.
- If the case cannot execute without certain conditions, they must be documented.

### Test Steps
- Number sequentially: `1. 2. 3.`
- Be specific to button names, menu paths, field names.
- Input data must specify exact values.
- For Level 2 granularity: each step tests one boundary/condition within the same functional item.
- Keep 2-5 steps per case; if a case exceeds 5 steps, evaluate whether to split it.

### Expected Result
- Must be specific, observable, and verifiable.
- Each step has a corresponding expected result.
- Include state changes during the operation.
- Avoid vague phrases like "display correctly" or "function normally".
- For errors: include exact error message text.
- Must be independently judgeable as pass/fail.

### Priority Assignment
- **P0 / High**: Core business paths, blocking issues, main workflows
- **P1 / Medium**: Important features, frequently used functions
- **P2 / Low**: General features, secondary functions, edge scenarios
- Never assign all cases to a single priority level
- Alias mapping: legacy labels `High` / `Medium` / `Low` map to `P0` / `P1` / `P2`; new output always uses P0/P1/P2

## Test Data Strategy

### Data-Driven Testing
Separate test logic from test data. Store data in external files (CSV, Excel, JSON, DB). The same test case executes with multiple data sets.

**When to use**: Login with multiple account types, form submission with various valid/invalid inputs, bulk import with different file formats.

**Template**:
```
| Data Set | Input | Expected Result |
|----------|-------|-----------------|
| Valid-1  | "user01" | Success |
| Valid-2  | "user123456" | Success |
| Invalid-1| "" | Error: username required |
| Invalid-2| "ab" | Error: min length 6 |
```

### Parameterization Design
For cases that differ only in input values, design one case with parameters:
- Use placeholders like `{username}`, `{password}`, `{amount}`
- Record parameter constraints in the "Test Data" field
- Specify value ranges and boundary values

### Mock / Stub Strategy
When dependencies are unavailable or unstable during test design:
- Document which external systems are mocked
- Specify mock response data for positive and negative scenarios

## Case Lifecycle

```
Create -> Review -> Maintain -> Archive
```

| Stage | Key Activities | Decision Criteria |
|-------|---------------|-------------------|
| **Create** | Write case following standard; self-review before submission | Completeness of fields, design rationale clear |
| **Review** | Peer review or group review; focus on coverage gaps and design clarity | Coverage ≥ 95% of requirements; no empty fields; steps clear and specific |
| **Maintain** | Update case when requirements change; add cases for new defects | Review within 1 sprint of requirement change |
| **Archive** | Archive obsolete cases; do not delete (for audit trace) | Case no longer applicable for 2+ versions |

### Maintenance Triggers
- Requirement changes (functional or UI)
- Defect found in production not covered by existing cases
- Test data or environment changes
- Process optimization (merge/split cases)

## Common Word Constraints

Use consistent terminology across the team:

| Preferred | Chinese | Alternatives to Avoid |
|-----------|---------|----------------------|
| Create | 新建 | Add, New, Insert |
| Query | 查询 | Filter, Search |
| Edit | 编辑 | Modify, Update |
| Delete | 删除 | Remove, Clear |
| Submit | 提交 | Save, Confirm |
| Import | 导入 | Upload (file scenarios only) |
| Export | 导出 | Download (file scenarios only) |

## 8-Dimension Quality Evaluation Framework

Evaluate test case quality across these 8 dimensions (0-10 scale). The detailed scoring rubrics, quantitative metrics, and anti-patterns live in [reference.md](reference.md) section: Detailed Scoring Rubrics — that is the single source of truth for score bands. Do not score from memory of an older rubric.

| # | Dimension | What it measures |
|---|-----------|------------------|
| 1 | Naming Convention | Share of cases following [Module][Platform] Feature - Condition - Validation Point |
| 2 | Structural Integrity | Substantive steps and expected results; preconditions filled when needed |
| 3 | Step Executability | Steps specific to buttons/fields/menus, directly executable by anyone |
| 4 | Expected Result Verifiability | Specific, observable, independently judgeable expected results |
| 5 | Test Design Method Diversity | Number of distinct design methods consciously applied |
| 6 | Positive/Negative Coverage | Balance of positive and negative cases (ideal ratio 2:1 to 4:1) |
| 7 | Priority Rationality | Differentiated, business-aligned P0/P1/P2 distribution |
| 8 | Test Data Specificity | Share of cases with concrete input values |

## Scoring Formula

**Composite Score** = round(unweighted average of 8 dimensions, 1)

Teams may apply custom weights for their context; any weights used must be documented in the evaluation report.

**Grade Mapping**:
- 8.0-10.0: Excellent (Benchmark)
- 6.0-7.9: Good
- 4.0-5.9: Needs Improvement
- 0-3.9: Poor

## Generation Workflow

When generating test cases from requirements:

1. **Determine Preferences**:
   - Defaults: Markdown format, Review dimension. Proceed directly without asking.
   - Only ask when the user's request is ambiguous or conflicts with the defaults.

2. **Perform Requirement Analysis**:
   - Complex or large requirements: apply all 5 analysis methods. Small features: at least Sentence-by-Sentence Analysis plus boundary consideration.
   - Extract: functional modules, business rules, exception scenarios, test data

3. **Design Test Cases**:
   - Select appropriate design methods from Test Design Methodology section
   - Follow Level 2 granularity by default
   - Apply naming convention and field rules

4. **Generate Output Files**:
   - Create timestamp-based filename: `{name}-v{yyyyMMdd_HHmmss}.md`
   - If the XMind outline is requested: also generate `{name}-v{yyyyMMdd_HHmmss}-xmind-outline.md` following the outline structures in reference.md
   - Structure according to selected dimension (Review or Execution)

5. **Self-Review**:
   - Run through Writing Checklist
   - Verify 8-dimension quality criteria
   - Ensure requirement coverage ≥ 95%

## Evaluation Workflow

When evaluating test cases:

1. **Read** the test case file and identify all authors. If author information is unavailable, evaluate the document as a single unit and state this in the report.
2. **Analyze** per author across the 8 dimensions using the quantitative metrics in reference.md
3. **Score** each dimension 0-10 with evidence
4. **Calculate** composite score (unweighted average unless the team defines weights). If the total case count per author is below 20, label the composite score as "low-confidence (small sample)" in the report — individual dimension scores and the composite are more volatile at small scale.
5. **Write** evaluation report with:
   - Score table per author
   - Strengths per author
   - Improvement suggestions per author
   - Team-wide common issues
   - Actionable recommendations

## Case Template

```
| Field | Value |
|-------|-------|
| Case ID | order_create_014 |
| Case Name | [Order Management][WEB] Order Creation - Product Quantity - Boundary Validation |
| Project | E-Commerce Platform |
| Version | V2.3.0 |
| Module | Order Processing |
| Case Type | Functional Test Case |
| Priority | P1 |
| Precondition | 1. User logged in with valid credentials<br>2. Products available in inventory |
| Test Steps | 1. Navigate to Order Management > Create Order<br>2. Select product and enter quantity as 0<br>3. Click Submit button<br>4. Enter quantity as 999<br>5. Click Submit button |
| Expected Result | 1. Order creation page loads successfully<br>2. Display error: "Quantity must be at least 1"<br>3. Display error: "Maximum order quantity is 100" |
| Postcondition | None |
```

## Writing Checklist

Before submitting test cases, verify:

### Pre-Generation Checks
- [ ] Output format determined (default: Markdown; add the XMind-importable outline only when requested)
- [ ] Export dimension determined (default: Review; Execution for test execution or automation)
- [ ] Requirement analysis applied proportionally (all 5 methods for complex requirements)

### Basic Completeness
- [ ] Naming follows [Module][Platform] Feature - Condition - Validation Point format
- [ ] Case ID follows primary_module_secondary_module_sequence_number format
- [ ] Precondition filled as needed (don't blindly write "None")
- [ ] Each step specifies button/field/menu names
- [ ] Each step has a corresponding expected result
- [ ] Expected results are specific and verifiable (no "correctly"/"normally")
- [ ] Priority distribution is reasonable (not all same level)
- [ ] Both positive and negative cases are covered
- [ ] Specific test data values are provided
- [ ] Cases are independent (running order does not affect results)
- [ ] Default Level 2 granularity (2-5 steps per case)
- [ ] Use consistent terminology (Create/Query/Edit/Delete/Submit)

### Design Quality
- [ ] At least one design method is consciously applied (equivalence, boundary, scenario, etc.)
- [ ] Input-output mapping is one-to-one (no ambiguous expected results)
- [ ] Boundary values are covered for numeric/length/date fields
- [ ] Empty/null/whitespace inputs are tested for text fields
- [ ] Cross-field validation is covered (e.g., start date > end date)
- [ ] Error messages include exact text, not just "error prompt"
- [ ] State changes are documented (before/after states)
- [ ] Data persistence is verified (create -> query -> update -> delete cycle)

### Layering & Types
- [ ] Test pyramid is considered during design (not all cases are E2E-level design)
- [ ] API cases cover all parameter combinations and error codes
- [ ] UI cases cover only cross-module critical paths
- [ ] Smoke cases are marked as P0 and cover main workflows

### Maintainability
- [ ] Case is traceable to a requirement ID
- [ ] Postcondition records impact scope when applicable
- [ ] Test data can be reproduced (not dependent on random production data)
- [ ] Case does not contain hard-coded values that change per environment

## Review Checklist (For Peer Review)

Reviewers use this checklist to verify case quality:

```
Review Item                              Pass  Fail  Notes
─────────────────────────────────────────────────────────
Naming follows standard format            □    □
ID is unique and reflects module hierarchy □    □
Preconditions adequately described        □    □
Steps executable (specific to UI elements) □    □
Expected results verifiable (specific)     □    □
Priority reasonably assigned               □    □
Granularity appropriate (Level 2 default)  □    □
Positive/negative coverage balanced        □    □
Test data specific                         □    □
Design method identifiable                 □    □
Traceable to requirements                  □    □
─────────────────────────────────────────────────────────
Review Conclusion: Pass / Needs Revision / Fail
Reviewer: __________  Date: __________
```

## Additional Resources

- For detailed scoring rubrics per dimension (single source of truth), see [reference.md](reference.md) section: Detailed Scoring Rubrics
- For the full requirement analysis methodology, see [reference.md](reference.md) sections: Requirement Analysis Methodology, Deep Requirement Analysis Examples
- For XMind-importable outline specifications and version management details, see [reference.md](reference.md) sections: XMind Format Specification, Version Management
- For example evaluations of real test cases, see [examples.md](examples.md)