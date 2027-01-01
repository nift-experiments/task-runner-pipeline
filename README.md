# Nift Task-Runner Pipeline — public migration configs

Consolidated public migration artifacts for **Operation Silverback Pipeline Round 2**: bounded, credential-free Nift v4.25 task-runner migrations of eight open-source repositories.

- Report: https://lab.nift.dev/sites/task-runners/
- Source migration configs: `projects/<project>/{faithful,agent}/.nift/config.json`
- Hosted CI workflow: `.github/workflows/ci.yml` (matrix of eight projects × faithful/agent)
- Pinned upstream commits and licenses: `PROVENANCE.json`, `ATTRIBUTION.md`

## Projects

| Project | Upstream repository | Pinned commit | Faithful | Agent-optimised |
|---|---|---|---|---|
| OpenCode | [anomalyco/opencode](https://github.com/anomalyco/opencode) | `088393d2ead9` | `projects/opencode/faithful/.nift/config.json` | `projects/opencode/agent/.nift/config.json` |
| TanStack Router | [TanStack/router](https://github.com/TanStack/router) | `32e6d1dec416` | `projects/tanstack-router/faithful/.nift/config.json` | `projects/tanstack-router/agent/.nift/config.json` |
| Hugging Face Transformers.js | [huggingface/transformers.js](https://github.com/huggingface/transformers.js) | `b29f6cbda02d` | `projects/transformers.js/faithful/.nift/config.json` | `projects/transformers.js/agent/.nift/config.json` |
| OpenAI Agents SDK TypeScript | [openai/openai-agents-js](https://github.com/openai/openai-agents-js) | `1935d342f291` | `projects/openai-agents-js/faithful/.nift/config.json` | `projects/openai-agents-js/agent/.nift/config.json` |
| Astro | [withastro/astro](https://github.com/withastro/astro) | `e586f14a5fa3` | `projects/astro/faithful/.nift/config.json` | `projects/astro/agent/.nift/config.json` |
| Cloudflare Workers SDK | [cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk) | `d60b13aa4ecf` | `projects/workers-sdk/faithful/.nift/config.json` | `projects/workers-sdk/agent/.nift/config.json` |
| FastF1 | [theOehrly/Fast-F1](https://github.com/theOehrly/Fast-F1) | `07d83bdc2676` | `projects/fastf1/faithful/.nift/config.json` | `projects/fastf1/agent/.nift/config.json` |
| Hugging Face Transformers | [huggingface/transformers](https://github.com/huggingface/transformers) | `ecff27cf19b4` | `projects/transformers/faithful/.nift/config.json` | `projects/transformers/agent/.nift/config.json` |

## What is included

Each generated config is a complete Nift v4.25 task file to copy to the upstream checkout's `.nift/config.json`. The configs orchestrate the upstream package managers, compilers, linters, test runners and generators; they do not modify application source, release workflows or upstream repositories.

- **Faithful**: conservative migration retaining upstream task boundaries and broad invalidation where practical.
- **Agent-optimised**: deduplicated source/test fingerprints, task-specific invalidation, split independent checks and protected cache boundaries for development loops.
- **Bounded profiles**: credential-free Linux local profiles. Full upstream matrices (Windows/macOS, GPU/model certification, browser farms, credentialed deploy/e2e, release publishing) remain upstream responsibilities.

## Use a config locally

```sh
# from a checkout of the pinned upstream commit
mkdir -p .nift
cp /path/to/projects/<project>/agent/.nift/config.json .nift/config.json
nift tasks --json
nift run verify --json
```

Nift v4.25.0 is required. The campaign certified archive binary SHA-256 is
`505eecf1697c871bc2f7dfc207fabbcd9c76e5c7b283a263102895baaf0f4ba9`
(archive `039b1b527e10f5b3c77ff11557fde560d43ed294b2f2dc12734bbd698d88de6e`).
The public GitHub release asset downloaded by `.github/workflows/ci.yml` is
verified against its published `SHA256SUMS` (`61e41cd4...` archive) and its
binary hash is recorded in each CI artifact; see `PROVENANCE.json`.

**Retrospective resolution (2027-01-01):** Retrospective v4.25.0 release
verification confirmed that both the certified archive binary (`505eecf1...`)
and the public GitHub release binary (`2c50eeaf...`) derive from the same
released source revision `a1e63417ec7346b7bb0caa17d5210bd1f6d9a147`. The
checksum difference was traced to compiler architecture defaults in the GitHub
release build environment (effective x86-64-v3 code generation); the public
Linux archive requires x86-64-v3, while the certified executable retains
baseline x86-64 compatibility. Subsequent correctness and performance testing
found no material general performance regression in the public executable,
subject to the statistical qualifications in the retrospective certification.
Dedicated-host benchmark measurements remain attributed to `505eecf1...`;
hosted CI results remain attributed to `2c50eeaf...`. Release-engineering
improvements are being incorporated into v4.26 development. The original
provenance note below is preserved as the historical observation.

## Hosted CI

The workflow checks out the pinned upstream commit, installs its dependencies using the upstream lockfiles, installs the official Nift v4.25.0 Linux release, overlays the selected migration config, runs `nift run verify --json`, verifies Nift cache integrity and uploads the reports. It does not invoke any upstream publish/deploy/release workflow.

## Safety and provenance

- No upstream repository or upstream CI workflow was modified or pushed.
- No publish/deploy/release task is declared.
- The bounded profiles require no model/API credentials or network model downloads.
- See `ATTRIBUTION.md`, `NOTICE.md` and `PROVENANCE.json` for upstream licenses, pins and evidence links.
