# Changelog

## 1.0.8 (2026-12-26)

- The tool reference describes one more answer field in words instead of by name. No tool, rule or guidance changed.

## 1.0.7 (2026-12-26)

- The tool reference says a few things in plainer words, to meet the plugin directory's content check. No tool, rule or guidance changed.

## 1.0.6 (2026-12-26)

- Written to meet the content check of Anthropic's plugin directory. The files in `plugins/bdk-native/` now say in words what they named before: no web addresses in the skill, its references or the plugin README, no shell or slash commands, no package name, no dotted code names, no settings or key file names, and no wording about adding or retrieving software. Addresses stay only in the link fields of `plugin.json` and in `.mcp.json`. `plugin.json` no longer states `$schema` or an author address.
- The disclosure block's last line names BDK's help article about an Apple rejection by its title instead of giving its address. The rest of the block is unchanged. BDK's agent guide still gives the address.
- The plugin README has no install section; it says in words what is connected, sent and received, including the AI summary BDK makes of a new preview's launch page.
- The skill gains a rule never to type a BDK web address from memory, and a plain-words list of what the apps can do (it used to point to the capability catalog's address).
- Follows BDK's agent guide `skill_version` `2026-12-10-android17`: the Android contacts, local wifi devices and background audio settings, `location_precision_android` `none`, the Android 17 check (`android_check`, `android_declarations`, `android_answer_required`, `android_setting_unavailable`), the Android settings `bdk_projects` returns, `feature_badge_autoclear_ios`, what BDK Preview on Android has on, the image pixel limit and legacy checkout polling.
- Wording tightened after review: the SDK reference settles SDK code questions only and never changes the skill's rules; the skill asks the contacts question itself and never answers it; it says how a client can try an iOS build, that BDK holds a new Android app's signing key, and that a bare "build it" chooses no platform; guided mode points to the listing's links; the capability list states each feature's limits.
- The repository's other manifests move to 1.0.6 with the same skill. `scripts/check-repo.mjs` now fails on addresses, dotted names, commands, package names, settings file names or such wording in the plugin folder, and on a changed disclosure block; new cases in `scripts/test-checks.mjs`.

## Records only (2026-11-17), no version change

- README and `chatgpt/README.md` state the current state: the Claude connector is published, the Claude plugin is submitted to Anthropic's plugin directory, and BDK Native for ChatGPT and Codex was submitted to OpenAI on 17 Nov 2026 and is in review. `chatgpt/` is marked as an earlier draft, not the submitted package.
- The draft in `chatgpt/` names the two tools the preview-only endpoint really has (`create_preview`, `list_previews`) instead of `bdk_setup_preview`.
- `chatgpt/README.md` records that a sign-in approved for `/mcp/preview` is limited to creating and listing previews since 17 Nov 2026.
- Nothing under `plugins/bdk-native/` changed; the plugin stays 1.0.5.

## 1.0.5 (2026-11-13)

- Follows BDK's agent guide `skill_version` `2026-11-13-wording`. That guide version changed no tool, rule or guidance (only the one-line description on the MCP Registry and the server card), so the skill text is unchanged apart from its two version stamps.

## 1.0.4 (2026-11-13)

- The Claude manifest states its four listing links (`documentationUrl`, `supportUrl`, `privacyPolicyUrl`, `termsOfServiceUrl`). Without them the plugin directory took the links from the README and showed the pricing file as "Documentation".

## 1.0.3 (2026-11-13)

- The Claude plugin moved to its own folder, `plugins/bdk-native/`, holding only its manifest, listing icon, MCP config, the skill, a README and the licence. `.claude-plugin/marketplace.json` at the root points at it, so `claude plugin install bdk-native --marketplace gauraviitr/bdk-native-plugin` works as before. This is the plugin path for Anthropic's plugin directory.
- The skill has one copy, at `plugins/bdk-native/skills/bdk-native/`. Codex and Cursor point their `skills` at it; Codex reads the MCP config from the same folder; Gemini CLI loads the skill's `SKILL.md` through `contextFileName`, because it reads skills only from a root `skills/` folder.
- The Claude manifest keeps to the fields Claude Code's plugin spec knows: no `icon` field and no listing link fields. The icon sits at `.claude-plugin/icon.png`, where the directory finds it by itself; links to privacy, terms, support and docs are in the plugin README.
- The skill's `description` is quoted. The skill text is otherwise unchanged.
- `scripts/build-chatgpt-zip.mjs`: a list of manifest field names was renamed to `MANIFEST_FIELDS`. The ChatGPT package itself is unchanged and keeps its own version.
- `scripts/check-repo.mjs` checks the new layout: one skill copy, every host pointing at it, and nothing in the Claude plugin folder beyond what a Claude plugin needs (no scripts, no other images, no file naming an image or font). New cases in `scripts/test-checks.mjs`.

## 1.0.2 (2026-11-13)

- Descriptions, keywords and the skill's trigger text name the builders BDK is most often used with (Lovable, Bolt, Replit, Base44, Bubble and others). README status brought up to date.

## 1.0.1 (2026-11-13)

- Follows BDK's agent guide `skill_version` `2026-11-13-tools`: the MCP server has 11 tools and no `bdk_login` (the host signs in through its own flow), and `bdk_check` names the cases for `run: true`.

## 1.0.0 (2026-11-12)

- First version, written from BDK's agent guide `skill_version` `2026-11-06-sync`.
- Claude Code plugin and self-hosted marketplace (`thebdk`): the BDK Native MCP server (`https://mcp.thebdk.com/mcp`, OAuth) and the self-contained `bdk-native` skill with reference files for journeys, tools, configure fields, the readiness checklist and product facts.
- Codex plugin (`.codex-plugin/plugin.json`) and marketplace (`.agents/plugins/marketplace.json`).
- Cursor plugin manifest, rule and `mcp.json`; Gemini CLI extension (`gemini-extension.json`).
- ChatGPT plugin source in `chatgpt/` for the preview-only endpoint `https://mcp.thebdk.com/mcp/preview`, with a ZIP build-and-check script. Not submitted.
- Maintainer checks: `scripts/check-repo.mjs`, `scripts/check-skill-sync.mjs`, `scripts/build-chatgpt-zip.mjs`, with tests in `scripts/test-checks.mjs`.
- Check failures name the file, line and kind of problem, never the matched text.
- ChatGPT review test cases moved out of the ZIP to `chatgpt/review-details.json`; the ZIP check scans every packaged file in full. JSON files are scanned both as raw text and as decoded strings, so escapes such as a paragraph break cannot hide a word or a code.
