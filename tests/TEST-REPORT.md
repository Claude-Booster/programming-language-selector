# Programming Language Selector Test Report

Run: `python -B tests/programming-language-selector/run_tests.py --skill <skill-folder>`

Date: 2026-12-11

Test result:

- 16 tests passed, 0 failed, 0 skipped on Python 3.12.14.
- 16 tests passed, 0 failed, 0 skipped on Python 3.14.10.
- 16 tests passed, 0 failed, 0 skipped on the workspace Python 3.15 interpreter.

Verified coverage:

- staged and installed tree existence;
- frontmatter field names and allowed-tools;
- MIT license and owner;
- no executable artifacts;
- reference resolution and exact reference layout;
- LF, UTF-8, no-BOM, and hidden-character checks;
- tree-wide forbidden-literal and absolute-path checks;
- static SVG structure and required assets;
- eval JSON shape and E-01 to E-12 trace IDs;
- README required sections and Markdown links;
- trust-boundary, refusal, and safety wording.

Static SkillSpector 2.13.9:

- exact release tree: complete;
- 14 of 14 components inspected;
- 0 findings;
- 0 suppressed findings;
- risk score 0;
- recommendation SAFE.

Language-model SkillSpector 2.13.9:

- static+LLM scan complete;
- 100 percent component coverage;
- 0 findings;
- 0 suppressed findings;
- risk score 0;
- recommendation SAFE;
- provider Claude CLI 2.1.341;
- self-run result, not NVIDIA certification.

Still not verified:

- live Claude Code tool-call behavior;
- fixture-backed E-01 to E-12 runs;
- SkillEvaluator Tier 1;
- SkillEvaluator Tier 3 no-skill baseline;
- macOS and Linux file behavior;
- real 32-bit runtime behavior;
- browser rendering of the SVG assets;

No NVIDIA certification or strict language-model SkillSpector compliance claim is made.
