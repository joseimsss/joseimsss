<p align="center">
  <img src="./assets/banner.svg" alt="Jose I — Open Source Builder" width="100%" />
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@joseimsss/launchlint">
    <img src="https://img.shields.io/npm/v/@joseimsss/launchlint?style=for-the-badge&color=D97757&labelColor=191918&logo=npm" alt="npm version" />
  </a>
  <a href="https://github.com/joseimsss/launchlint/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/joseimsss/launchlint/ci.yml?style=for-the-badge&color=4F9D69&labelColor=191918&label=CI" alt="CI Status" />
  </a>
  <a href="https://github.com/users/joseimsss/projects/1">
    <img src="https://img.shields.io/badge/Roadmap-LaunchLint-D97757?style=for-the-badge&labelColor=191918&logo=github" alt="LaunchLint Roadmap" />
  </a>
</p>

---

### About Me

I'm **Jose I** (`@joseimsss`) — based in **Spain**, studying **Marketing & Advertising** while building **open-source developer tools, CLIs, and AI/MCP integrations**.

I focus on the gap between **software engineering** and **growth/marketing reliability**: catching broken attribution, privacy leaks, and technical SEO regressions automatically in code and CI before anything ships.

---

### Featured Project · [`@joseimsss/launchlint`](https://github.com/joseimsss/launchlint)

> **Pre-launch auditor for web apps, landing pages, and marketing campaigns** — *CLI + TypeScript SDK + GitHub Action + MCP Server*.

- **UTM & GA4 Attribution Guard:** flags internal links carrying `utm_*` (which split sessions in GA4), parameter typos (`utm_campaing`), missing pairs, unnormalized casing, and `301/302` redirects that strip query strings.
- **Open Graph, Canonical & JSON-LD:** catches relative `og:image` / `canonical` URLs that break previews on X, LinkedIn, and WhatsApp, plus malformed Schema.org JSON-LD.
- **Privacy & Security:** detects accidental PII/secret leaks (`email`, `token`, `phone`) in query strings and unsafe `target="_blank"` links.
- **Built-in MCP Server:** lets AI assistants (Claude, Cursor, Antigravity) audit landings and normalize campaign URLs natively.

```bash
npx @joseimsss/launchlint ./dist
npx @joseimsss/launchlint https://example.com --live-links --origin https://example.com
```

---

### Recent Open Source Contributions

| Project | Contribution | Status |
| :--- | :--- | :--- |
| [`samanhappy/mcphub`](https://github.com/samanhappy/mcphub/pull/1600) | Advertise MCP Apps capability under `extensions` and `experimental` | `Merged` |
| [`UKGovernmentBEIS/inspect_ai`](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6836) | Preserve assistant output text without `type` in Responses bridge | `Open` |
| [`reticlehq/reticle`](https://github.com/reticlehq/reticle/pull/2576) | Skip lease URL rewrite when `sessionStorage` holds the id | `Open` |
| [`Kohei-Wada/taskdog`](https://github.com/Kohei-Wada/taskdog/pull/1303) | Optimistic locking & concurrent disjoint update merging | `Open` |
| [`pnp/cli-microsoft365`](https://github.com/pnp/cli-microsoft365/pull/7719) | Add `cli accesstoken refresh` command with 100% test coverage | `Open` |
| [`apiflask/apiflask`](https://github.com/apiflask/apiflask/pull/788) | Register nested component schemas for parameters, headers & base response | `Open` |
| [`dexie/Dexie.js`](https://github.com/dexie/Dexie.js/pull/2376) | Sync purpose promotion & user state hydration after token refresh | `Open` |
| [`thesysdev/openui`](https://github.com/thesysdev/openui/pull/1771) | Guard `window.matchMedia` calls in SSR/jsdom environments | `Open` |

---

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-191918?style=for-the-badge&logo=typescript&logoColor=D97757" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-191918?style=for-the-badge&logo=nodedotjs&logoColor=D97757" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-191918?style=for-the-badge&logo=python&logoColor=D97757" alt="Python" />
  <img src="https://img.shields.io/badge/React-191918?style=for-the-badge&logo=react&logoColor=D97757" alt="React" />
  <img src="https://img.shields.io/badge/Astro-191918?style=for-the-badge&logo=astro&logoColor=D97757" alt="Astro" />
  <img src="https://img.shields.io/badge/Vitest-191918?style=for-the-badge&logo=vitest&logoColor=D97757" alt="Vitest" />
  <img src="https://img.shields.io/badge/GitHub_Actions-191918?style=for-the-badge&logo=githubactions&logoColor=D97757" alt="GitHub Actions" />
</p>
