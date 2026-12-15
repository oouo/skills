---
name: java-best-practices
description: >-
  Use when writing, modifying, debugging, or reviewing Java source or tests, or answering questions
  about Java behavior. Relevant .java files can establish the language when the request omits it.
  Covers domain naming, Google Java formatting, comments, JDK compatibility, and defensive coding.
  Skip build-only tasks.
---

# Java Best Practices

## Overview

Use the Google Java Style Guide for style, the Alibaba Java Development Manual for defensive
coding, and the target JDK's contracts for runtime behavior. For attribution or conflicting
guidance, consult the [source notes](references/source-notes.md).

## When to Use

- For implementation, debugging, and Java comment or Javadoc edits, follow the target module's
  conventions and limit edits to the requested scope. Standalone documentation, build, and
  deployment tasks are outside scope.
- For a review, keep the worktree read-only and apply the rules relevant to the diff.
- For a Java behavior question, go directly to the relevant contract. Ask for the JDK version
  only when it changes the answer and the target release cannot be inferred.

## Instructions

### Establish the baseline

Read the applicable repository instructions, nearby code, and target module's build settings.
Check the compiler release or, where set separately, the source and target levels. Use those
settings with the module's toolchain and runtime requirements to select APIs and language
features. Keep the existing release and preview settings. Check unfamiliar APIs against
documentation for that release. Preserve established API, serialization, framework, and
nullability contracts.

### Establish evidence for behavior claims

- For behavior changes and semantic comments, distinguish intended behavior from current behavior.
  Derive expectations from the user's requirement or an established contract; inspect implementation
  paths and observed checks to establish current behavior.
- Support non-obvious claims, such as no side effects, idempotency, nullability, or thread safety,
  with an inspected source location, relevant check, or version-specific contract. Trace applicable
  normal, no-op, and failure paths through helpers, including state changes before a return or throw.
  Treat names and existing comments as leads to verify.
- When evidence is missing, narrow the claim or mark it unverified. Resolve uncertainties that
  affect correctness before making a change that depends on them; continue independent work.

### Apply the rules that match the change

For changes affecting behavior, signatures, or result use, trace relevant callers and check how
return values affect application behavior.
Retain return information required by that behavior or an established contract; otherwise simplify
within the task scope. Verify compatibility from actual consumers and integration requirements,
not visibility alone. If external consumers or reflective/framework entry points cannot be checked,
preserve the existing contract and report the compatibility limit; an empty local search does not
establish that a contract is unused.

Read every reference section that applies, including when one expression involves several
contracts (for example, decimal equality in a map key).

- For decimal precision and equality, boxed values, bean names, enum metadata, null, or `Optional`,
  read [Values and API contracts](references/java-contracts.md#values-and-api-contracts).
- For collection construction, mutability, null elements, iteration, arrays, views, or lookup,
  read [Collections](references/java-contracts.md#collections).
- For string accumulation or delimited fields, read [Text](references/java-contracts.md#text).
- For executors, virtual threads, thread-local context, or parallel streams,
  read [Concurrency](references/java-contracts.md#concurrency).
- For switches, text blocks, records, patterns, or sealed types,
  read [Language features](references/java-contracts.md#language-features).
- For failure signaling, exception handling, closing, unlocking, interruption, or logging,
  read [Resources and failures](references/java-contracts.md#resources-and-failures).

### Choose names at the call site

- Use the domain term for what the code actually does. When gifts rotate and each request selects
  the active one, `GiftRotation` describes the rule. `GiftSchedule` can suggest a background job.
- Read a shared type's name as callers see it in signatures and declarations. After a nested-type
  import, `Map<Integer, Gift>` loses the enclosing class's context. If each value represents a
  rotation configuration entry, `Map<Integer, RotationGiftConfig>` makes that role visible.
  A nested type can stay with the class that owns it.
- Keep short names when the surrounding code supplies the meaning, such as `gift` in a loop over
  `activeGifts`. Add a qualifier when it distinguishes concepts the caller needs to tell apart.

### Structure and document Java code

- Use early returns or continues for exceptional cases. Split independent business steps into
  action-named methods. Name intermediate values, business thresholds, and sentinel values.
- Inspect any user-named reference class for comment language, terminology, and level of detail.
  Follow explicit user and repository rules; otherwise apply the comment forms below.
- Use `/** ... */` Javadoc for class, field, and method declaration comments, including non-public
  members. Describe class responsibilities, field semantics, and method contracts; include
  threading requirements, idempotency, and boundary behavior where relevant.
- Put implementation-specific rationale beside the relevant statements inside the method,
  using `//` or `/* ... */`. Preserve caller-visible constraints when shortening comments.
- Explain business rules, units, and exceptional boundaries in the project's comment language
  with English half-width punctuation and the project's sentence-ending convention. Explain
  non-obvious field units, special values, collection keys/values, and array indexes as needed.
  Document units, nullability, and boundaries of public and protected APIs in Javadoc.
  Reuse inherited documentation and omit redundant descriptions of obvious accessors.
- Add `@author` and `@since` when the project's or user-designated reference's convention calls for
  them. Verify values for the target class or change; matching a reference's style does not
  establish its author or release as the values for this change.
  Ask only when a required value cannot be established; never invent an author or release.
- Use explicit imports, conventional modifier order, braces around control-flow bodies, and
  uppercase `L` for long literals. Group overloads and constructors, use `@Override` where
  legal, qualify static members with their class, and keep type-use annotations with their type.
- Reserve `UPPER_SNAKE_CASE` for deeply immutable `static final` constants. Use `lowerCamelCase`
  for loggers and mutable `static final` objects.

### Format changed handwritten Java files

1. Select only changed handwritten Java files. Leave generated sources to their generator.
2. Use the repository's configured `google-java-format` task or pinned formatter within that
   scope. If no formatting task is configured, check build scripts and local tooling for an
   existing `google-java-format` CLI. Verify the actual executable with `--version` and `--help`.
3. Let the formatter handle wrapping, two-space indentation, K&R braces, and the Google Style
   100-column limit with its documented exceptions.
4. Remove unused imports from each selected file, including those unused before the edit.
   Use `--skip-removing-unused-imports` only when a separate step handles cleanup. If the
   project formats layout separately, run `--fix-imports-only --skip-sorting-imports --replace`
   with the verified CLI to preserve import order.
5. Check both layout and unused imports. A layout-only check can pass with unused imports.
   Recheck the import pass with removal enabled, using `--dry-run --set-exit-if-changed`
   in place of `--replace` when supported. Otherwise compare stdout with each file.
   Inspect the diff for unrelated edits.

### Verify and report

- For behavior changes, choose a targeted check that distinguishes the required outcome from a
  plausible wrong one. Check state changes and failure effects when relevant, as well as return
  values. Use the independently established expectation above; copying the implementation into
  an assertion does not validate its behavior. Run the relevant compilation, tests, and static checks.
- Check new, edited, and affected existing comments against the inspected behavior and the project's
  form, placement, language, and punctuation rules. For comment-only or formatting-only edits,
  limit verification to those changes and required project checks; no full test workflow is needed.
- Finish by accounting for each affected contract and semantic claim: it has supporting evidence
  and an observed relevant check, or an explicit unverified boundary. For comments, source inspection
  can be that check. Claim a runtime behavior was verified only when an executed check covered it;
  formatting and compilation alone do not establish behavior.
- Report the change, decisive evidence, actual check results, and remaining limits, including
  unavailable formatting or tests. Keep this concise; no separate evidence report is required.
- For review findings, give the location, failure condition, impact, and repair. Distinguish
  correctness defects from style violations. Report in the user's language.

## Skill maintenance

When changing this skill's behavior, use the isolated cases in [evals/README.md](evals/README.md).
Keep evaluation prompts and grading criteria out of ordinary Java task context.
