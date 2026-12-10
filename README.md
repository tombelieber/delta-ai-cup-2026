<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/logo-light.svg">
    <img alt="Delta" src="./docs/assets/logo-dark.svg" width="420">
  </picture>
</p>

<h3 align="center">Learn it. Try it. Keep the evidence.</h3>
<p align="center">Turns a short captioned YouTube clip into a source-linked lesson, two application exercises, saved-source recall, a local topic map, and an editable 7-slide PowerPoint.</p>

<p align="center">
  <a href="#preview"><strong>Preview</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#product-and-pilot-scope"><strong>Pilot Scope</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#run-the-source"><strong>Run Locally</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#google-stack-and-evidence"><strong>Architecture &amp; Evidence</strong></a>
</p>

<p align="center">
  <a href="https://github.com/tombelieber/delta-ai-cup-2026/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/tombelieber/delta-ai-cup-2026?style=flat-square&color=6D28D9&logo=github&logoColor=white&label=Stars"></a>
  <a href="./package.json"><img alt="React + Vite + Node 24" src="https://img.shields.io/badge/React%20%2B%20Node-24%2B-6D28D9?style=flat-square&logo=nodedotjs&logoColor=white"></a>
  <a href="./docs/submission/technologies.md"><img alt="Google Cloud Run + Firebase + Gemini" src="https://img.shields.io/badge/Google%20Stack-Gemini%20%C2%B7%20Cloud%20Run%20%C2%B7%20Firebase-4285F4?style=flat-square&logo=googlecloud&logoColor=white"></a>
  <a href="./extension"><img alt="Chrome Pilot Extension" src="https://img.shields.io/badge/Chrome-Pilot%20Extension-1E1B4B?style=flat-square&logo=googlechrome&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=XokomcChqWs"><img alt="Watch 170s Working Demo" src="https://img.shields.io/badge/Watch%20170s%20Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <a href="https://delta-assistant-613646062582.us-central1.run.app/learn?study=1"><img alt="Open Learning Website" src="https://img.shields.io/badge/Learning%20Website-6D28D9?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://delta-511903.web.app"><img alt="Install Chrome Pilot" src="https://img.shields.io/badge/Chrome%20Pilot-1E1B4B?style=for-the-badge"></a>
  <a href="https://x.com/Tangwingho"><img alt="Follow @Tangwingho on X" src="https://img.shields.io/badge/X%20%40Tangwingho-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://www.threads.com/@tomtang3.ai"><img alt="Follow @tomtang3.ai on Threads" src="https://img.shields.io/badge/Threads%20%40tomtang3.ai-101010?style=for-the-badge&logo=threads&logoColor=white"></a>
</p>

<p align="center">
  &#11088; <em>Star this repo if you want passive YouTube watching turned into source-linked practice &amp; recall.</em>
</p>

> [!NOTE]
> **Current qualification (21 October 2026):** The website pilot and independent Delta LIVE storefront are deployed. Actual Sandbox cancellation, decline, capture, once-only grant, and refund withdrawal passed. A native-caption learning case and an actual seven-slide PPTX save/open passed; these do not establish universal YouTube support or Chrome Web Store installation. LIVE expiration delivery is verified, while actual LIVE capture/paid fulfilment remains unobserved. Chrome Web Store publication is pending. See [current launch status](docs/submission/launch-status.md), [payment evidence](docs/submission/payments.md), and [operator setup](docs/starter-pack-setup.md).

---

## Preview

<table>
  <tr>
    <td width="66%" align="center">
      <img src="./docs/verification/ui-readability-2026-10-20/after-lesson-desktop.jpg" alt="Delta Learning Workspace with source-linked lesson and PPTX export" width="100%" />
      <br /><sub><strong>Source-Linked Learning Workspace</strong> &mdash; timestamped caption spans, practice exercises, recall, and 7-slide PPTX export</sub>
    </td>
    <td width="34%" align="center">
      <img src="./docs/verification/ui-readability-2026-10-20/after-panel-map.jpg" alt="Delta My Map topic universe panel" width="100%" />
      <br /><sub><strong>Local Topic Map (&ldquo;My map&rdquo;)</strong> &mdash; revisit saved video records grouped by interest</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://www.youtube.com/watch?v=XokomcChqWs"><strong>&#9654; Watch the 170-second working demo</strong></a> (My map visual walkthrough starts at 1:38) &middot;
  <a href="https://delta-assistant-613646062582.us-central1.run.app/privacy.html">Privacy</a> &middot;
  <a href="https://delta-assistant-613646062582.us-central1.run.app/support.html">Support</a>
</p>

---

## Product and pilot scope

1. Install the unpacked Chrome pilot using the onboarding instructions at [delta-511903.web.app](https://delta-511903.web.app), or use the [learning website](https://delta-assistant-613646062582.us-central1.run.app/learn?study=1) directly. This source does not assert Chrome Web Store approval or a one-click Store install.
2. Sign in with Google on the website. Ordinary accounts have **US$0.50 lifetime estimated AI allowance**, with a separate strict **less-than-US$0.10 estimated session allowance**. It is not a cash balance and does not reset daily.
3. Choose an available prepared excerpt or supply matching timestamped captions. The implemented extension Learn handoff reads ordinary visible YouTube transcript content; captions may be unavailable, and a supported native-caption case was qualified, rather than every YouTube video.
4. Request teaching, practise against an AI-authored key, ask about saved sources, and export a seven-slide PPTX. Watching or matching a key does not prove mastery, factual accuracy, or an exam score.
5. Website **My map** accepts local metadata and meters requested classifications. A model's high-confidence label is not calibrated accuracy. Website and extension libraries remain separate.

**Availability:** The operator may pause generation at the project budget or provider boundary. This source snapshot is not a guarantee of current live generation, provider region eligibility, universal YouTube support, or installed-extension end-to-end qualification. Saved deterministic work and exports are designed to remain usable without further AI. Check the deployed UI for availability.

---

## Run the source

Requires **Node.js 24+** and **pnpm 11.25.0**:

```bash
corepack enable
corepack prepare pnpm@11.25.0 --activate
pnpm install --frozen-lockfile
pnpm test
pnpm build
pnpm build:extension
cp .env.example .env.local
pnpm start
```

In another terminal run `pnpm dev`, then open `http://127.0.0.1:5173`. The example intentionally disables AI and the study API; it contains no credentials or access to the hosted operator project. See [Setup](docs/submission/setup.md) for private configuration and source inputs.

---

## Google stack and evidence

Firebase Hosting serves onboarding; Cloud Run serves the React/Vite website and Node API. Firebase Authentication verifies Google identity, Firestore holds numeric credit accounting, and the Gemini Developer API (`gemini-3.8-flash`) generates bounded content. PptxGenJS creates editable exports.

- [Architecture](docs/submission/architecture.md) &middot; [Technologies](docs/submission/technologies.md) &middot; [Performance evidence](docs/submission/performance.md)

<details>
<summary><strong>Snapshot Provenance &amp; Licensing Boundary</strong></summary>
<br />

This public tree derives from source snapshot `6f659082b5a155866bc64bc6dbe6853f9e54cfb6` and starts with **new history**. It excludes original Git history, credentials, private agent/strategy materials, raw prepared captions, private viewing records, real account fixtures, runtime caches, learner capabilities, demo automation, and media. Synthetic unit-test identities are artificial examples. Runtime brand icons are included; episode/demo screenshots are not redistributed. The onboarding HTML/CSS is included, while its approved screenshots remain on the live site and are not bundled.

The pinned `gemini-3.8-flash` model and provider policy are preserved. Deployment identifiers in code are policy identifiers, not API credentials. Free and paid provider modes require their respective verified operator configuration; the example enables neither. Provider terms, supported regions, age requirements, hosting costs, and application estimates remain separate concerns.

No existing `LICENSE` file was present in the locked source. This snapshot does not invent an open-source license or grant third-party media rights.

</details>

---

Built by Tom Tang ([X `@Tangwingho`](https://x.com/Tangwingho) &middot; [Threads `@tomtang3.ai`](https://www.threads.com/@tomtang3.ai) &middot; [GitHub `@tombelieber`](https://github.com/tombelieber)).
