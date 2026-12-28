# PRAXO-CORE for JavaScript

PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. JavaScript consumes the TypeScript Core build. This is a sample, not an independent contract implementation. Sample source version `0.9.0` is bound to `SPEC_VERSION` `0.4.0` and `typescript/v0.28.0`; no separate package is published.

## At a glance

| Field | Value |
| --- | --- |
| Type | Sample (TypeScript) (sample only; no independent Core) |
| Host Framework Implementation | [TypeScript Core](https://github.com/axisvela/praxo-core-typescript) |
| Host package | `@axisvela/praxo-core` |
| Host install/use | `npm install @axisvela/praxo-core` |
| Host documentation | https://axisvela.github.io/praxo-core/languages/typescript/ |
| Sample source tag | [`javascript/v0.9.0`](https://github.com/axisvela/praxo-core/tree/javascript/v0.9.0) |
| Current sample version | `0.9.0` |
| Contract | `SPEC_VERSION` `0.4.0` |
| Registry publication | not published (sample only) |
| Documentation | https://axisvela.github.io/praxo-core/languages/javascript/ |
| License | MIT |

## Highlights

- Host Core: [TypeScript repository](https://github.com/axisvela/praxo-core-typescript) · [TypeScript documentation](https://axisvela.github.io/praxo-core/languages/typescript/) · package `@axisvela/praxo-core`
- Sample mirror: [axisvela/praxo-core-javascript](https://github.com/axisvela/praxo-core-javascript) (tutorials, examples, and reference applications)
- [`examples/`](https://github.com/axisvela/praxo-core/blob/main/language/javascript/examples/): runnable sample and README.

## Quick start

This repository contains sample tutorials, examples, and reference applications for **JavaScript** over the [TypeScript Core](https://github.com/axisvela/praxo-core-typescript). The host Core is not vendored here; install or check out the host package/repository first:

- Host package: `@axisvela/praxo-core`
- Host install/use: `npm install @axisvela/praxo-core`
- Host repository: https://github.com/axisvela/praxo-core-typescript
- Host documentation: https://axisvela.github.io/praxo-core/languages/typescript/

Sample instructions live in [`language/javascript/README.md`](language/javascript/README.md) and [`language/javascript/examples/README.md`](language/javascript/examples/README.md). Those commands use canonical monorepo paths; in this standalone sample mirror, use the host Core checkout or package and adapt the import/classpath as documented by the host Core.

Canonical sample command (from a monorepo checkout):

```bash
cd language/typescript
npm ci
npm run build
cd ../..
node language/javascript/examples/sample.mjs
```

## Examples

Examples live under [`language/javascript/examples`](language/javascript/examples).

| Entry | What it shows |
| --- | --- |
| [examples guide](language/javascript/examples/README.md) | JavaScript consumes the TypeScript Core; it is a sample, not a second contract implementation. The TypeScript package compiles to CommonJS and works from Node 20+. |
| [kelivela](language/javascript/examples/kelivela) | This example uses the TypeScript Core KELIVELA adapter from JavaScript. It writes and reads a UTF-8 file, executes a command, and exposes the five `fs.*` tools. |
| [sample.mjs](language/javascript/examples/sample.mjs) | Runnable governed allow/deny sample source. |

## Scenario Tutorials

No language-specific `Tutorial/` slices are recorded for JavaScript yet. Use the host Core examples and the shared tutorial catalog:

- [TypeScript representative chain](https://github.com/axisvela/praxo-core-typescript/tree/main/language/typescript/examples/representative-chain)
- [TypeScript advanced delegation](https://github.com/axisvela/praxo-core-typescript/tree/main/language/typescript/examples/advanced-delegation)
- [Host Core examples](https://github.com/axisvela/praxo-core-typescript/tree/main/language/typescript/examples)
- [Tutorial Plan](https://axisvela.github.io/praxo-core/getting-started/tutorial-plan/)
- [100 candidate agent scenarios](https://axisvela.github.io/praxo-core/getting-started/agent-scenarios/)
- [Tutorial Catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/)

## Reference Applications

Reference application sources live under `language/javascript/application`. See each README for implementation scope and validation status.

| Path | What it shows |
| --- | --- |
| [application](language/javascript/application) | PRAXO-CORE (praxo-core, praxocore) can embed a governed agent loop in an existing javascript host without owning its identity, data, or business effects. |
| [support-chatbot](language/javascript/application/support-chatbot) | A JavaScript support-chatbot reference application that reads one fixed ticket, answers with a review-only drafted reply, and never sends a message. The chatbot uses the TypeScript Core from Node ESM. |

## Boundaries

Reference application source is not end-to-end portfolio acceptance; follow each README's scope and evidence.
JavaScript is a sample-only usage of the TypeScript Core, not an independent Core implementation or separate package. Policy, tool-scope, approval, and execution controls are inherited from the host Core.
PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-once execution, complete sandbox isolation, production security certification, live-provider behavior, or physical safety from this sample.

## Community

- X: <https://x.com/axisvela>
- Weibo: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- Documentation: <https://axisvela.github.io/praxo-core/>
- Architect: <https://axisvela.architect.pub>

## Repository layout

- `language/javascript/README.md` - sample overview and host boundary
- `language/javascript/examples/` - runnable sample sources and examples README
- `language/javascript/application/` - reference application sources when recorded
- `LICENSE` - MIT license
- Host Core source is linked, not vendored here

## Canonical source

- Canonical source: https://github.com/axisvela/praxo-core/tree/main/language/javascript
- Host Framework Implementation: https://github.com/axisvela/praxo-core-typescript
- Host documentation: https://axisvela.github.io/praxo-core/languages/typescript/
- Mirror repository: https://github.com/axisvela/praxo-core-javascript
- Release index: https://axisvela.github.io/praxo-core/languages/registry-status/

This repository is a sample-only discovery mirror of the canonical JavaScript tutorials, examples, and reference applications. The monorepo remains the canonical source of truth; the host Core source remains in its dedicated repository. The mirror's `main` branch tracks current source, not a release snapshot. Source tags refer to the canonical monorepo and are not necessarily present in this mirror; syncing the branch does not publish mirror tags or registry packages.

MIT licensed.
