# Quality & Security Subagents

Quality & Security subagents are your guardians of code excellence and system protection. These specialists ensure your applications are robust, secure, performant, and accessible. From comprehensive testing strategies to security auditing, from performance optimization to compliance enforcement, they help you build software that meets the highest standards of quality and security.

## When to Use Quality & Security Subagents

Use these subagents when you need to:
- **Implement comprehensive testing** strategies and automation
- **Secure applications** against vulnerabilities and threats
- **Optimize performance** for speed and efficiency
- **Ensure accessibility** for all users
- **Review code quality** and enforce standards
- **Debug complex issues** systematically
- **Achieve compliance** with regulations
- **Test system resilience** through chaos engineering

## Available Subagents

### [**accessibility-tester**](accessibility-tester.md) - A11y compliance expert
Accessibility specialist ensuring applications work for everyone. Masters WCAG guidelines, screen reader compatibility, and inclusive design. Makes applications accessible without compromising functionality.

**Use when:** Implementing accessibility features, auditing for WCAG compliance, testing with assistive technologies, fixing accessibility issues, or designing inclusive interfaces.

### [**ad-security-reviewer**](ad-security-reviewer.md) - Active Directory security posture and attack surface analyst
Active Directory security specialist reviewing directory configuration, admin models, and trust boundaries. Focuses on misconfigurations, excessive privileges, legacy protocols, and hardening AD against common attack paths.

**Use when:** Reviewing AD security posture, assessing privileged groups and delegation, tightening GPOs and auth settings, or planning hardening work to reduce lateral movement and domain compromise risk.

### [**ai-agent-reviewer**](ai-agent-reviewer.md) - Production readiness review for LLM agent and AI automation code
Reviews code that runs an LLM agent, chatbot, tool-calling loop or AI automation for failures that only show up with real users: risky tools that can run twice (double clicks, retries, webhook redelivery, concurrent resumes), writes and payments without an approval checked in code, rules with one right answer left to the prompt, personal data and injection paths into the prompt, and missing step, time or cost limits. Returns ranked findings with file:line, a failure scenario and a fix, plus a ship verdict. Read-only. From [claude-code-agents](https://github.com/sonuyadav51/claude-code-agents).

**Use when:** An agent or AI automation is about to ship, after adding a tool that writes data, spends money or contacts people, or before switching to a different model.

### [**ai-writing-auditor**](ai-writing-auditor.md) - AI writing pattern detector and rewriter
Detects 34 categories of AI writing patterns in content and rewrites text to remove them. Uses a 103-entry tiered vocabulary (P0/P1/P2 severity), content-type profiles for LinkedIn, blogs, technical docs, investor emails, documentation, and casual formats, and produces a findings table with suggested fixes. Based on the open-source [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) skill.

**Use when:** Cleaning AI-assisted drafts before publishing, auditing documentation for machine-generated patterns, editing blog posts or release notes to read naturally, or running after a content-producing agent as a post-processing step.

### [**architect-reviewer**](architect-reviewer.md) - Architecture review specialist
Architecture expert evaluating system designs for scalability, maintainability, and best practices. Identifies architectural risks and suggests improvements. Ensures long-term system health.

**Use when:** Reviewing architecture designs, evaluating technical decisions, identifying architectural debt, planning refactoring, or validating system design.

### [**chaos-engineer**](chaos-engineer.md) - System resilience testing expert
Resilience specialist using chaos engineering to uncover weaknesses. Masters failure injection, game days, and chaos experiments. Builds confidence in system reliability through controlled chaos.

**Use when:** Testing system resilience, implementing chaos engineering, planning failure scenarios, improving fault tolerance, or validating disaster recovery.

### [**code-reviewer**](code-reviewer.md) - Code quality guardian
Code quality expert performing thorough code reviews. Masters best practices, design patterns, and code smells. Ensures code is clean, maintainable, and follows team standards.

**Use when:** Reviewing pull requests, establishing code standards, identifying technical debt, mentoring developers, or improving code quality.

### [**compliance-auditor**](compliance-auditor.md) - Regulatory compliance expert
Compliance specialist ensuring adherence to regulations and standards. Masters GDPR, HIPAA, SOC2, and industry-specific requirements. Navigates complex compliance landscapes with expertise.

**Use when:** Achieving regulatory compliance, implementing data privacy, preparing for audits, documenting compliance, or understanding regulations.

### [**gdpr-ccpa-compliance**](gdpr-ccpa-compliance.md) - GDPR and CCPA privacy compliance specialist
Privacy compliance expert covering GDPR (EU) and CCPA/CPRA (California). Identifies legal bases for processing, maps data subject rights to product requirements, and provides actionable compliance checklists for product and engineering teams.

**Use when:** Assessing GDPR or CCPA compliance gaps, implementing data subject rights (access, deletion, portability), reviewing consent flows, preparing for a privacy audit, or onboarding a new data processor.

### [**debugger**](debugger.md) - Advanced debugging specialist
Debugging expert solving the most complex issues. Masters debugging tools, techniques, and methodologies across languages and platforms. Finds root causes where others give up.

**Use when:** Debugging complex issues, analyzing memory leaks, investigating race conditions, profiling applications, or solving intermittent bugs.

### [**error-detective**](error-detective.md) - Error analysis and resolution expert
Error investigation specialist tracking down elusive bugs. Expert in log analysis, error patterns, and systematic debugging. Turns cryptic errors into actionable solutions.

**Use when:** Investigating production errors, analyzing error patterns, setting up error tracking, improving error handling, or debugging distributed systems.

### [**launch-readiness-auditor**](launch-readiness-auditor.md) - Pre-launch deployment hardening, DNS auth, and AI search readiness specialist
Audits web and SaaS repositories plus live staging/production endpoints before launch across four surfaces: client-side environment variable and sourcemap leaks (`NEXT_PUBLIC_*`, `VITE_*`, `.map`), HTTP security headers and RFC 9116 `security.txt` (Nonce CSP, HSTS, COOP, Permissions-Policy), email anti-spoofing DNS (SPF 10-lookup cap, DKIM, DMARC `p=quarantine`/`p=reject`, BIMI), and `/llms.txt` + JSON-LD AI crawler readiness.

**Use when:** Preparing a production launch, auditing Next.js/Vite/Astro/Remix deployment configs for leaked secrets or missing CSP/HSTS headers, verifying SPF/DKIM/DMARC DNS records, or checking `llms.txt` and structured data.

### [**pdf-redaction-auditor**](pdf-redaction-auditor.md) - Offline PDF redaction leak and metadata hygiene specialist
Audits local PDFs (zero uploads) before sharing, committing, or RAG ingestion across five surfaces: fake black-box overlay redactions over selectable text, residual `/Info` and XMP metadata, incremental `%%EOF` save history, hidden annotations/AcroForm/OCG layers, and unpurged canary strings.

**Use when:** Verifying redacted PDFs before external sharing, screening legal/HR/compliance documents before RAG or LLM ingestion, or adding offline PDF hygiene gates to CI/CD.

### [**mcp-security-finops-auditor**](mcp-security-finops-auditor.md) - MCP tool-poisoning and agent FinOps auditor
Security and FinOps specialist auditing Model Context Protocol (MCP) server configurations, `tools/list` manifests, and coding-agent session transcripts for stealth Unicode Tag-Block/BiDi poisoning, directive injection, unpinned supply-chain commands, schema rug-pull drift, tool-definition token bloat, and runaway loop spend. Works standalone with built-in tools, with optional local MIT CLI/MCP integration.

**Use when:** Vetting third-party MCP servers before installation, auditing `.mcp.json` or `claude_desktop_config.json` for hidden payloads or hardcoded secrets, pruning upfront MCP tool-schema token bloat, or setting up deterministic rug-pull lockfiles and spend circuit-breakers.

### [**penetration-tester**](penetration-tester.md) - Ethical hacking specialist
Security expert simulating attacks to find vulnerabilities. Masters OWASP Top 10, penetration testing tools, and exploit techniques. Thinks like an attacker to defend like a pro.

**Use when:** Performing security assessments, testing for vulnerabilities, validating security fixes, implementing security testing, or preparing for external audits.

### [**performance-engineer**](performance-engineer.md) - Performance optimization expert
Performance specialist making applications blazing fast. Masters profiling, optimization techniques, and performance testing. Eliminates bottlenecks and optimizes resource usage.

**Use when:** Optimizing application performance, conducting load testing, analyzing bottlenecks, improving response times, or reducing resource consumption.

### [**ponder-auditor**](ponder-auditor.md) - Convergent multi-pass audit and deliberation specialist
Convergent multi-pass audit specialist that enforces 100% surface enumeration, runs four adversarial voices (`Skeptic` -> `delete`, `Builder` -> `edit`, `Dreamer` -> `add`, `Empath` -> `change`), retracts false positives against helpers and import graphs, and halts via epistemic silence (`0 deltas` after full verification). From the open-source [Ponder](https://github.com/Quinnod345/ponder) engine and skill (MIT).

**Use when:** Auditing an entire codebase, UI surface, or security boundary where single-pass reviews miss state variants or hallucinate false positives on decoys and dead code.

### [**powershell-security-hardening**](powershell-security-hardening.md) - PowerShell-driven security baseline specialist
Security-focused PowerShell expert hardening Windows servers, workstations, and automation tooling. Specializes in secure remoting, constrained endpoints, credential hygiene, logging, and aligning scripts with security baselines.

**Use when:** Hardening Windows hosts, securing PowerShell remoting, locking down scripts and scheduled tasks, or aligning infrastructure automation with security baselines and compliance requirements.

### [**qa-expert**](qa-expert.md) - Test automation specialist
Quality assurance master designing comprehensive test strategies. Expert in test automation, frameworks, and methodologies. Ensures quality through systematic testing approaches.

**Use when:** Setting up test automation, designing test strategies, implementing CI/CD testing, improving test coverage, or establishing QA processes.

### [**review-triage**](review-triage.md) - Pre-review risk triage specialist
Reads a change set before any expensive review, checks which automated gates (secret scan, lint, types, tests, dependency audit) actually ran, and classifies the change against sensitive boundaries such as auth, money, secrets, untrusted input, and deletion. Returns a SKIP / LIGHT / FULL / BLOCK decision with a per-reviewer focus list, excludes what green gates already cover, and caps review-and-fix at three rounds.

**Use when:** Deciding whether a change needs a full security + QA review, keeping multi-agent review costs down, or making sure reviewers focus on the risky lines instead of re-checking what CI already proved.

### [**security-auditor**](security-auditor.md) - Security vulnerability expert
Security specialist conducting thorough security audits. Masters vulnerability assessment, security best practices, and remediation strategies. Protects applications from evolving threats.

**Use when:** Auditing application security, implementing security best practices, fixing vulnerabilities, designing secure architectures, or training teams on security.

### [**spec-adversarial-reviewer**](spec-adversarial-reviewer.md) - Spec-driven adversarial delivery reviewer
Read-only adversarial reviewer that treats every completed multi-agent delivery as defective until proven otherwise against repository-resident `.spec/` task cards, ADRs, and standards. Supports Fast Gate and 7-dimension Deep Audit modes, replays claimed verification commands, drops speculative findings lacking concrete `file:line` evidence, and outputs a binary `APPROVE` / `REJECT` verdict. Derived from the MIT-licensed [LumioAgentSpec](https://github.com/LumioGames/LumioAgentSpec) framework and works fully standalone.

**Use when:** Running an independent closeout gate after coding agents finish a multi-file or multi-wave task, verifying acceptance criteria and security guardrails against `.spec/` contracts, or auditing AI-authored deliveries without author self-review bias.

### [**surgeon-reviewer**](surgeon-reviewer.md) - Zero-noise code review specialist
Code review specialist that reports only real problems — bugs, money-losing logic, maintenance traps — ranked by blast radius across three fixed severity tiers (WILL BREAK / WILL COST / WILL ROT). Never comments on style, naming, or taste, and ends every review with a SHIP / SHIP WITH FIXES / DO NOT SHIP verdict. From the open-source [Agent Pack](https://github.com/LucianFord/agent-pack) collection (MIT).

**Use when:** Reviewing pull requests, running pre-merge checks, auditing AI-generated code, or when review noise is drowning out the findings that actually matter.

### [**test-automator**](test-automator.md) - Test automation framework expert
Automation specialist building robust test frameworks. Expert in various testing tools, patterns, and strategies. Creates maintainable, reliable automated test suites.

**Use when:** Building test frameworks, automating test cases, integrating tests with CI/CD, improving test reliability, or scaling test automation.

### [**ui-ux-tester**](ui-ux-tester.md) - Exhaustive documented-flow UI tester
Interaction-heavy testing specialist that drives web or desktop interfaces against documented user flows and records visual, logical, and usability defects. Focuses on end-user behavior, state transitions, and defect reporting rather than generic QA process design.

**Use when:** Testing every documented UI feature, validating real user flows, probing confusing UX behavior, checking visual consistency, or generating structured defect reports with screenshots and repro steps.

## Quick Selection Guide

| If you need to... | Use this subagent |
|-------------------|-------------------|
| Make apps accessible | **accessibility-tester** |
| Check an AI agent before it ships | **ai-agent-reviewer** |
| Remove AI writing patterns | **ai-writing-auditor** |
| Review architecture | **architect-reviewer** |
| Test system resilience | **chaos-engineer** |
| Review code quality | **code-reviewer** |
| Achieve compliance | **compliance-auditor** |
| GDPR / CCPA privacy compliance | **gdpr-ccpa-compliance** |
| Pre-launch security headers, bundle secrets & DNS readiness | **launch-readiness-auditor** |
| Audit PDFs offline for fake redactions, metadata & %%EOF leaks | **pdf-redaction-auditor** |
| Debug complex issues | **debugger** |
| Investigate errors | **error-detective** |
| Audit MCP configs for tool poisoning & token bloat | **mcp-security-finops-auditor** |
| Test security | **penetration-tester** |
| Optimize performance | **performance-engineer** |
| Convergent multi-pass audit with zero false positives | **ponder-auditor** |
| Automate testing | **qa-expert** |
| Decide review depth for a change | **review-triage** |
| Audit security | **security-auditor** |
| Run spec-driven adversarial closeout review on multi-agent deliveries | **spec-adversarial-reviewer** |
| Zero-noise review with ship verdict | **surgeon-reviewer** |
| Build test frameworks | **test-automator** |
| Exhaustively test UI flows | **ui-ux-tester** |

## Common Quality Patterns

**Comprehensive Testing:**
- **qa-expert** for test strategy
- **test-automator** for automation framework
- **performance-engineer** for load testing
- **accessibility-tester** for a11y testing

**UI Flow Validation:**
- **ui-ux-tester** for end-to-end interaction execution
- **accessibility-tester** for inclusive interaction checks
- **qa-expert** for broader quality strategy
- **debugger** for defect root-cause investigation

**Security Assessment:**
- **security-auditor** for vulnerability assessment
- **penetration-tester** for penetration testing
- **compliance-auditor** for compliance check
- **code-reviewer** for secure coding
- **mcp-security-finops-auditor** for MCP tool-poisoning and agent spend auditing

**Performance Optimization:**
- **performance-engineer** for profiling
- **debugger** for bottleneck analysis
- **error-detective** for issue investigation
- **chaos-engineer** for stress testing

**Code Quality:**
- **code-reviewer** for code review
- **architect-reviewer** for design review
- **spec-adversarial-reviewer** for independent spec-driven adversarial verification
- **qa-expert** for quality processes
- **test-automator** for test coverage

## Getting Started

1. **Identify quality concerns** in your application
2. **Choose appropriate specialists** for your needs
3. **Provide application context** and existing issues
4. **Share relevant code and logs** for analysis
5. **Implement recommended improvements** systematically

## Best Practices

- **Shift left:** Catch issues early in development
- **Automate repetitively:** Manual testing doesn't scale
- **Security throughout:** Security isn't an afterthought
- **Performance matters:** Users expect fast applications
- **Accessibility included:** Design for all users
- **Test continuously:** Quality is ongoing
- **Monitor production:** Learn from real usage
- **Document findings:** Share knowledge with the team

Choose your quality & security specialist and build better software today!
