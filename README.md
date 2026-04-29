# shopify-wireframe

A Claude Code skill that generates grey-box HTML wireframes for Shopify Dawn theme stores. Translates a finalized copy document into a structured page layout — section order justified by the CRO audit, Dawn build complexity tagged on every section, real copy dropped into grey-box layouts for client approval.

## What it does

- Generates desktop (1280px) and mobile (390px) wireframes for Homepage and PDP
- Tags each section with Dawn build complexity (**Native** / **Custom Liquid** / **App Block**)
- Annotates every section with a CRO rationale tied to the audit
- Outputs human-readable HTML for client approval and machine-readable structure for Figma Make / Claude Code / Cursor
- Pipeline position: runs **AFTER** the CRO audit and **AFTER** copy is finalized

## Inputs required

| Input | Source |
|---|---|
| `[CRO_AUDIT]` | [cro-audit-skill](https://github.com/ShahzDevAventures/cro-audit-skill) output |
| `[COPY_DOC]` | [ecommerce-copywriter](https://github.com/ShahzDevAventures/ecommerce-copywriter) output |
| `[PAGE_TYPE]` | Homepage or PDP |

## Install

```bash
npx skills add ShahzDevAventures/shopify-wireframe
```

## License

MIT — see [LICENSE](./LICENSE)
