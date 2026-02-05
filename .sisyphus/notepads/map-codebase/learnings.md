# Learnings

## External References for Codebase Mapping Documentation

### 1. arc42 Template (Architecture Documentation)
**Source**: https://arc42.org/overview
**Type**: Comprehensive architecture communication template (12 sections)

**Headings Structure**:
1. **Introduction & Goals** - Fundamental requirements, quality goals, stakeholders
2. **Constraints** - Regulations and external constraints
3. **Context & Scope** - External systems & interfaces
4. **Solution Strategy** - Core ideas and solution approaches
5. **Building Block View** - Structure of source code, modularization
6. **Runtime View** - Important runtime scenarios
7. **Deployment View** - Hardware, infrastructure & deployment
8. **Crosscutting Concepts** - Cross-cutting topics (technical details)
9. **Architectural Decisions** - Important decisions (not described elsewhere)
10. **Quality Requirements** - Quality tree, quality scenarios
11. **Risks & Technical Debt** - Known problems and risks
12. **Glossary** - Important and specific terms

**Key Insight**: arc42 is designed for architecture documentation, not specifically codebase mapping, but the Building Block View (section 5) is most relevant for code structure.

---

### 2. MDCode.io Code Documentation Template
**Source**: https://mdcode.io/docs/templates/code-docs
**Type**: Codebase-specific documentation template (4 main sections)

**Headings Structure**:
- **Project Overview**
  - Project architecture
  - Tech stack overview
  - Dependencies
  - Project structure
  - Getting started guide
- **Code Structure**
  - Directory structure
  - Module organization
  - Design patterns
  - Code conventions
  - Best practices
- **API Reference**
  - Function signatures
  - Class documentation
  - Method descriptions
  - Parameters guide
  - Return values
- **Package Info**
  - Package versions
  - Installation guide
  - Configuration options
  - Environment setup
  - Build process

**Key Insight**: More focused on codebase structure and organization compared to arc42.

---

### 3. SEI/Carnegie Mellon SAD Template
**Source**: https://wiki.sei.cmu.edu/confluence/display/SAD/Software+Architecture+Documentation+Template
**Type**: Software Architecture Document template (based on "Views and Beyond" methodology)

**Headings Structure**:
1. Documentation Roadmap and Overview
2. Architecture Background
3. Views
4. Mapping Between Views
5. Referenced Materials
6. Glossary and Acronyms

**Key Insight**: Emphasizes multiple architectural views and their relationships.

---

### 4. CodeSee First Codebase Map Best Practices
**Source**: https://docs.codesee.io/docs/first-map-best-practices
**Type**: Practical codebase mapping guidelines

**Best Practices**:
- **One Topic, One Map** - Recommend one topic per codebase map
- **Remove everything that isn't relevant** - Focus on files/folders relevant to specific flow
- **Use file browser to hide/show connected files**
- **Select many** files at once for bulk operations

**Key Insight**: Focuses on granular, topic-specific mapping rather than comprehensive documentation.

---

### 5. Heretto Code Documentation Best Practices
**Source**: https://www.heretto.com/blog/best-practices-for-writing-code-documentation
**Type**: General code documentation best practices

**Key Principles**:
- Document why, not just what
- Keep documentation close to code it describes
- Use automated documentation tools where possible
- Keep documentation up-to-date with code changes

---

### 6. Common Patterns Across Templates

**Frequently Used Headings**:
- **Project Overview / Introduction** - Present in all templates
- **Structure / Architecture** - Describing the codebase organization
- **Context / Scope** - What's included and what's not
- **Dependencies / Tech Stack** - External libraries and tools
- **Getting Started** - Quick start guide
- **Glossary** - Terminology definitions

**Less Common but Valuable**:
- **Decisions / Rationale** - Why certain choices were made
- **Risks / Technical Debt** - Known problems
- **Crosscutting Concerns** - Patterns that span multiple modules
- **Quality Requirements** - Performance, security, maintainability goals

---

### 7. Recommendations for Codebase Mapping Document

Based on these external references, a codebase mapping document should include:

**Essential Sections**:
1. **Project Overview** - High-level description and purpose
2. **Directory Structure** - Visual tree of codebase organization
3. **Tech Stack & Dependencies** - Frameworks, libraries, tools
4. **Key Modules** - Important components and their relationships
5. **Entry Points** - Main files, routers, initialization points
6. **Data Flow** - How data moves through the system
7. **API / Interfaces** - External integrations and public APIs

**Optional but Valuable**:
8. **Architectural Decisions** - Key design choices with rationale
9. **Known Issues / Technical Debt** - Areas needing improvement
10. **Development Guidelines** - Coding standards and conventions


---

## Codebase Analysis Findings (2026-02-05)

---

## Stack & Integrations Analysis Findings (2026-02-05)

### Project Nature

This is **NOT a traditional software codebase**. It is a documentation-based AI agent configuration project containing:
- System prompts for multi-agent investment research
- SKILL.md files defining agent behaviors for OpenClaw platform
- Workflow documentation and setup guides

### Key Architectural Patterns Discovered

1. **Hierarchical Multi-Agent Orchestration**: Central orchestrator coordinates 5 specialized worker agents
2. **Four-Phase Pipeline**: Macro → Selection → Deep → Compilation
3. **Dual Output Format**: All agents produce both JSON (machine) and MD (human) outputs
4. **Confidence-Based Iteration**: Agents retry with more sources if confidence < threshold
5. **Weighted Scoring Matrix**: Both industry selection and ticker analysis use multi-factor weighted scoring

### Critical Paths

| Entry Point | File |
|-------------|------|
| Setup guide | `DEDICATED_AGENTS_SETUP_GUIDE.md` |
| Master prompts | `speculative-growth-agent-prompts-v2.md` |
| Orchestrator | `investment-orchestrator-v2/SKILL.md` |

### Version Differences

v2.0 introduces:
- Phase 1.5 (industry selection) agent
- Minimum 8 sources per ticker (was unspecified)
- Verbose MD reports alongside JSON
- Dual report output (executive + detailed)

### Documentation Created

- `.planning/codebase/ARCHITECTURE.md` (213 lines)
- `.planning/codebase/STRUCTURE.md` (152 lines)
- `.planning/codebase/STACK.md` (119 lines)
- `.planning/codebase/INTEGRATIONS.md` (152 lines)

### Integration Categories Identified

| Category | Services | Evidence |
|----------|----------|----------|
| Financial Data | Alpha Vantage, Financial Datasets | `quick-start-guide-v2.md:17-19` |
| Research/Search | Perplexity, Brave Search | `DEDICATED_AGENTS_SETUP_GUIDE.md:97-114` |
| Memory/Files | MCP Memory, Filesystem | `DEDICATED_AGENTS_SETUP_GUIDE.md:118-127` |
| Reasoning | Sequential Thinking | `DEDICATED_AGENTS_SETUP_GUIDE.md:131-135` |

### Non-Traditional Codebase Insight

When analyzing AI agent skill projects:
- Primary "code" is structured Markdown with embedded YAML/JSON
- No traditional package managers; dependencies are MCP server URLs
- Configuration distributed across SKILL.md frontmatter and inline blocks
- Evidence-based documentation requires file:line references into .md files


---

## Codebase Mapping Template Headings - Recommended Structure (2026-02-05)

Based on research across multiple documentation standards and best practices:

### Core Headings (Essential)

1. **Project Overview**
   - Purpose and goals
   - High-level description
   - Target users/audience

2. **Directory Structure**
   - Visual tree representation
   - Key directories explained
   - File naming conventions

3. **Tech Stack & Dependencies**
   - Frameworks and libraries
   - Version requirements
   - External tools/services

4. **Key Modules & Components**
   - Main functional areas
   - Module responsibilities
   - Inter-module relationships

5. **Entry Points**
   - Main application files
   - Initializers and bootstrap code
   - API endpoints/routes

6. **Data Flow**
   - How data moves through system
   - Key transformations
   - Storage/integration points

7. **Configuration**
   - Environment variables
   - Config file locations
   - Build/deployment settings

### Advanced Headings (Optional but Valuable)

8. **Architectural Decisions**
   - Key design choices
   - Rationale for decisions
   - Alternatives considered

9. **API & External Interfaces**
   - Public API documentation
   - Third-party integrations
   - Data contracts

10. **Code Conventions**
    - Naming standards
    - Pattern usage
    - Linting/formatting rules

11. **Testing Strategy**
    - Test organization
    - Test coverage expectations
    - Test execution commands

12. **Known Issues & Technical Debt**
    - Areas needing improvement
    - Planned refactoring
    - Legacy code notes

13. **Glossary**
    - Domain-specific terms
    - Acronym definitions
    - Project-specific jargon

### Best Practices for Effective Codebase Maps

- **Topic-Focused Maps**: Create separate maps for major subsystems (CodeSee principle)
- **Visual Aids**: Use diagrams, tree views, and code snippets
- **Keep Current**: Update with structural changes
- **Reference Links**: Include links to relevant docs, issues, or PRs
- **Multiple Perspectives**: Consider creating views for different audiences (new hires, architects, developers)

### Template Variations by Project Type

**Monolithic Applications**:
- Emphasize module boundaries and communication patterns
- Include data flow and state management

**Microservices/Distributed Systems**:
- Focus on service boundaries and communication protocols
- Include deployment topology and infrastructure

**Libraries/SDKs**:
- Highlight public API surface
- Include usage examples and integration guides

**Documentation/Config Projects** (like this one):
- Focus on file organization and purpose
- Include workflow descriptions and tooling setup
- Document AI/agent orchestration patterns

---

## Conventions & Testing Analysis Findings (2026-02-05)

### Project Type Discovery
- **Type**: OpenClaw/OpenClaude agent skills project (markdown-based prompt engineering)
- **No compiled source code**: No TypeScript, JavaScript, Python, etc.
- **No package managers**: No package.json, requirements.txt, etc.
- **No linting/formatting tools**: No ESLint, Prettier, EditorConfig

### Key Conventions Identified

1. **YAML Frontmatter**: Skills use standardized frontmatter with name, description, version, tags
2. **File Naming**: SKILL.md (uppercase) for skills, kebab-case for directories
3. **Bilingual Content**: Agent instructions in Russian, configuration in English
4. **ASCII Diagrams**: Box-drawing characters for workflow visualization
5. **Embedded Configuration**: YAML/JSON blocks within markdown
6. **Semantic Versioning**: MAJOR.MINOR.PATCH with version in filename

### Testing Approach (Non-Traditional)

Since no automated test framework exists, quality is ensured through:
- **Confidence Thresholds**: 70% (macro), 80% (ticker), user-configurable
- **Source Count Requirements**: 5 min (macro), 8 min (ticker)
- **Iteration Loops**: Up to 3 retries when thresholds not met
- **Schema Validation**: JSON structure validation between agent phases
- **Error Handling Matrices**: Structured fallback behaviors in YAML

### Documentation Created

- `.planning/codebase/CONVENTIONS.md` (128 lines)
- `.planning/codebase/TESTING.md` (160 lines)

