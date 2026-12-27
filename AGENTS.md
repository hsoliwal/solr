# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# AGENTS.md for Apache Solr

While README.md and CONTRIBUTING.md are mainly written for humans, this file is a condensed knowledge base for LLM coding agents on the Solr codebase. See https://agents.md for more info and how to make various coding assistants consume this file. Also see `dev-docs/how-to-contribute.adoc` for some guidelines when using genAI to contribute to Solr.

## Licensing and Dependencies

- Follow Apache Software Foundation licensing rules, avoid adding a dependency with a banned license
- Always apply the Apache License to new source files
- All versions must be delcared in `gradle/libs.versions.toml`, never build.gradle files
- Try first declaring a dependency without a version (the version might already be in a BOM); and if fails to resolve _then_ specify a version
- Always run `gradlew updateLicenses resolveAndLockAll --write-locks` after adding or changing a dependency. See `dev-docs/gradle-help/dependencies.txt` for more info

## Build and Development Workflow

- When done or preparing to commit changes to java source files, be sure to run `gradlew tidy` to format the code.  Don't bother beforehand.
- Always run `gradlew check -x test` before declaring a feature done

## Code Quality and Best Practices

- Use the project's custom `EnvUtils` to read system properties. It auto converts env.var SOLR_FOO_BAR to system property solr.foo.bar
- Be careful to not add non-essential logging! If you add slf4j log calls, make sure to wrap debug/trace level calls in `logger.isXxxEnabled()` clause
- Validate user input. For file paths, always call `myCoreContainer.assertPathAllowed(myPath)` before using
- Never use fully-qualified-names when an import statement will resolve ambiguity.
- SolrJ & "api" modules should use the latest Java 17 language features as appropriate.  Other modules can use Java 21.

## Running Tests

- See `dev-docs/gradle-help/tests.txt` for hints on running tests
- To run a specific test: `gradlew :solr:core:test --tests "org.apache.solr.search.TestCaffeineCache"`
- To run a specific BATS test: `gradlew iTest --tests test_adminconsole_urls.bats`
- The randomization seed is important.  To repeat a failing tests, pass the same seed given in the failure by adding to Gradle: `-Ptests.seed=HEXADECIMALHERE`.
- Test output goes to `solr/<module>/build/test-results/test/outputs/OUTPUT-<fully.qualified.TestName>.txt` (stdout/stderr log) and `solr/<module>/build/test-results/test/TEST-<fully.qualified.TestName>.xml` (JUnit XML with pass/fail/error details)
- To scan test output for a specific issue across already-run tests: `grep -rl "pattern" solr/*/build/test-results/test/outputs/`

## Writing Tests

- When adding a test to an existing suite/file, keep the same style / design choices
- When adding a *new* Java test suite/file:
    - Subclass SolrTestCase, or if SolrCloud is needed then SolrCloudTestCase
    - If SolrTestCase and need to embed Solr, use either EmbeddedSolrServerTestRule (doesn't use HTTP) or SolrJettyTestRule if HTTP/Jetty is relevant to what is being tested.
    - Use SolrTestCase instead of SolrTestCaseJ4 for new tests
- System properties set in a test are restored after each test by the base classes (`SystemPropertiesRestoreRule`); do not add `try/finally` + `System.clearProperty` cleanup
- For BATS shell integration tests in `solr/packaging/test/`:
    - Always use `run <command>` followed by `assert_output --partial "..."` or `refute_output --partial "..."` instead of capturing output into local variables and using `[[ ]]` comparisons
    - Avoid patterns like `local var=$(cmd | grep ...); [[ "$var" == *"..."* ]]` — use `run cmd` + `assert_output`/`refute_output` instead
- Avoid `Thread.sleep`; fixed sleeps waste build time on every run and can flake under load.
    - Have the other thread signal when it reaches a point, e.g. complete a `CompletableFuture` that the test thread `get`s with a timeout.
    - If you must poll, use `org.apache.solr.util.TimeOut#waitFor` (solr-core) rather than a hand-rolled sleep loop.
    - Derive timeouts from what they bound and define them as constants, e.g. `ABORT_DEADLINE_MS = SlowServlet.DELAY_MS / 2`, not a bare `2, SECONDS`.

## Documentation

- For major or breaking changes, add a prominent note in reference guide major-changes-in-solr-X.adoc
- Always consider whether a reference-guide page needs updating due to the new/changed features. Target audience is end user. To write or edit a page, see `dev-docs/ref-guide/` and the "About This Guide" page (`solr/solr-ref-guide/modules/getting-started/pages/about-this-guide.adoc`), which says how examples are presented to readers
- For changes to build system and other developer-focused changes, consider updating or adding docs in dev-docs/ folder
- Keep all documentation including javadoc concise
- New classes should have some javadocs
- Changes should not have code comments communicating the change, which are instead great comments to leave for code review / commentary

## Developer Docs Index

Before diving into code on these topics, read the matching doc in `dev-docs/`. When adding a new dev doc, add a line here.

Internals:

- `dev-docs/overseer/overseer.adoc` — Overseer: cluster state updates, ZkStateWriter, collection API message flow
- `dev-docs/shard-split/shard-split.adoc` — SPLITSHARD: shard/replica states, tlog buffering during split
- `dev-docs/distributed-update-internals.adoc` — SolrCloud update path: routing, `_version_`/optimistic concurrency, tlog durability, replication acks, shard terms (user-facing consistency model: ref-guide page `solrcloud-update-consistency.adoc`)
- `dev-docs/plugins-modules-packages.adoc` — plugin/module/package concepts
- `dev-docs/apis.adoc`, `dev-docs/apis-v2-conventions.adoc` — API design and v2 conventions
- `dev-docs/ui/` — new Admin UI architecture, component development, testing

Process & tooling:

- `dev-docs/solr-source-code.adoc`, `git.adoc`, `IDEs.adoc`, `jvms.adoc` — build and dev environment
- `dev-docs/ref-guide/` — ref-guide authoring (AsciiDoc syntax, Antora templates)
- `dev-docs/dependency-upgrades.adoc`, `lucene-upgrade.md`, `working-between-major-versions.adoc` — upgrades and branch management
- `dev-docs/releasing.adoc`, `changelog.adoc`, `asf-jenkins.adoc` — release and CI process

## Changelog

- We use the "logchange" tooling to manage our changelog. See `dev-docs/changelog.adoc` for details and conventions
- To scaffold a new changelog entry, run `gradlew writeChangelog` (JIRA) or `gradlew writeChangeLogPr` (no JIRA), and then edit the new file located in `changelog/unreleased/`.
- Do not add a changelog entry before a JIRA issue or a Github PR is assigned, as one is required.

## Issue Tracking (JIRA)

Solr issues are tracked at https://issues.apache.org/jira (project key `SOLR`). The anonymous REST API works; no auth or scraping needed:

- Search: `curl "https://issues.apache.org/jira/rest/api/2/search?jql=<url-encoded JQL>&fields=summary,status,resolution&maxResults=10"` with JQL like `project=SOLR AND text~"some phrase" ORDER BY updated DESC`
- Single issue (with comments): `curl "https://issues.apache.org/jira/rest/api/2/issue/SOLR-12345?fields=summary,description,comment"`

## Git Branches and Repository History

- This repo's history predates the Lucene/Solr split: before Solr 9.0, Solr was released jointly with Lucene from a combined `lucene-solr` repository. Commits and tags from that era are still present here.
- Release tags come in two families — check both when doing any git-blame/version archaeology (e.g. figuring out which Solr version something was added or deprecated in), or you will silently get a too-recent answer for anything before the split:
    - `releases/lucene-solr/X.Y.Z` — joint releases, pre-9.0 (Solr versions up to 8.x)
    - `releases/solr/X.Y.Z` — standalone Solr releases, 9.0 onward
- Exclude `releases/lucene/*` (pure Lucene releases, not Solr), and `grafts/*` / `history/branches/*` refs (historical/graft markers, not real releases) from any version lookup.
- Example pattern to find the earliest release containing a commit: `git tag --contains <hash> | grep -E '^releases/(solr|lucene-solr)/[0-9]+\.[0-9]+(\.[0-9]+)?$' | sed -E 's#^releases/(solr|lucene-solr)/##' | sort -V | head -1`
- The active development branch is `main`; its in-progress version is the `baseVersion` string in the root `build.gradle`. Maintenance branches for prior lines follow the `branch_9x`, `branch_10x`, etc. naming pattern.

## Security

For security findings, follow the project's threat model:
[THREAT_MODEL.md](THREAT_MODEL.md) — the trust boundaries, the load-bearing
auth+authz / trusted-environment posture, the properties Solr provides vs. those
left to the operator (notably: never expose an unauthenticated Solr to an
untrusted network; SSRF via `shards`/streaming is bounded by operator network
controls; risky features are off by default), and the recurring non-findings.
Reporting is via [SECURITY.md](SECURITY.md). Route any scanner/AI-generated
finding through `THREAT_MODEL.md` section 13 before reporting.


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->


<!-- MOP-RDE-1 -->
## MOP-RDE-1 · Recursive design and verification

For each work item, including repairs, proposals, documentation and tests, apply these four steps at the smallest affected scope. Keep the record proportional to the change.

1. Discover the requirement, actor, nouns, verbs, constraints, source revision, open questions and acceptance conditions.
2. Structure the high-level design. Identify owners, services, interfaces, trust boundaries and affected callers.
3. Realize the detailed design. Check existing libraries, donors and recipes before adding code. Record the selected stack, middleware, algorithm, provenance, license and compatibility gaps. Preserve existing contracts.
4. Validate with positive and negative cases. Trace intent down to the changed unit and evidence back to its consumers. Record diff, lint, compile, tests and runtime results separately. Distinguish PASS, FAIL, HOLD, NOT_RUN and NOT_COVERED. Treat summaries and model suggestions as candidates.

Turn each unresolved, contradicted or withdrawn FAQ into a source-linked requirement for the next pass. Recheck affected dependents until no new questions arise. A stable list can still have open work. Respect stricter local rules, privacy, licensing and approval requirements. This guidance grants no access or release authority.
<!-- /MOP-RDE-1 -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1 — mandatory all-module donor-first / debug-log development
All bugs, docs, proposals, enhancements, refactors, tests: pinned donor/license/API/fixture discovery before code; reuse > compose > bridge > adapt > fork > implement only typed gap. Apply M3/MOP, FAQDD, SYNEXIA-LDD, CPU-first knowledge compiler/Luhn/Sumy, bounded CpuLLM only for typed residual. Project->module->package->class->method->caller/callee/import drilldown, typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured debug logging (trace/span, contract hash, redacted shapes, branch, outcome, time), good/bad trace comparison and first-divergence bug isolation. Logs are evidence not semantic proof. Preserve stricter AGENTS, donor provenance, source/binary/behavior/security/privacy and independent bottom-up diff/lint/compile/tests/runtime gates; NOT_RUN != PASS. Small Maven-first plugins, OpenAPI only for established HTTP, recursive process refinement, source-pinned GitHub and Google Drive deposits; no archives or secrets.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
