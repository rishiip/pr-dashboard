# PR Dashboard

A standalone, single-file pull request dashboard built on GitHub's public API — no backend, no build step, no dependencies to install. Works for individual engineers tracking their own PRs or engineering leads reviewing their team's activity.

**[Live Demo →](https://rishiip.github.io/pr-dashboard)**

---

## What it does

- Loads all open PRs for any GitHub user across all their organisations and public repos
- Surfaces PRs that need action — stale, no reviewer, approved but not merged
- Shows real-time activity via notifications (reviews, CI results, PR state changes)
- Generates a ready-to-paste Slack message for any engineer based on their PR state
- Everything runs in the browser — your token never leaves your machine

---

## Getting started

### 1. Get a GitHub Personal Access Token

Go to [github.com/settings/tokens](https://github.com/settings/tokens) → **Tokens (classic)** → **Generate new token (classic)**

- Name it `pr-dashboard`
- Set expiry to 90 days (recommended)
- Check **`repo`** and **`read:org`** scopes only
- Copy the token

### 2. Open the dashboard

Open `index.html` in your browser, or visit the deployed GitHub Pages URL. Paste your token into the Settings panel (gear icon).

### 3. Add engineers

Open the Engineer dropdown → use the **Add engineer** field at the bottom → enter a GitHub username or paste a `github.com/username` URL. Engineers are saved in your browser and persist across sessions.

---

## Features

| Feature | Description |
|---------|-------------|
| **Summary Strip** | 5 metrics — All PRs, Needs Attention, No Reviewer, Oldest PR, Stale Drafts. Click any to filter. |
| **Ready to Merge** | PRs approved with no outstanding change requests — shows only when no filter is active. |
| **Needs Attention** | PRs open 4+ weekdays or with no reviewer assigned. |
| **Stale Drafts** | Draft PRs open 7+ weekdays — invisible to all other signals. |
| **Notifications** | Last 30 activities per engineer — reviews, CI results, merges. Auto-polls every 5 minutes. |
| **Slack Message** | Generates a formal plain-text Slack message for the active engineer based on the current filter. |
| **Sticky Bar** | Compact filter bar that appears when you scroll down — all controls remain accessible. |
| **Include Assigned PRs** | Opt-in setting (gear icon) that also shows open PRs the engineer is assigned to but didn't author. Marked with an **Assigned** badge. Off by default. |
| **Repo Filter** | Scope the dashboard to a single repository. Last selection is remembered across engineer switches. |
| **Dark / Light mode** | Theme toggle in the topbar. Preference persists in localStorage. |
| **Keyboard shortcuts** | Full keyboard navigation — press `⌘ /` to see all shortcuts. |
| **About page** | Built-in documentation covering every feature, accessible from the footer. |

---

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `E` | Open Engineer dropdown |
| `R` | Open Repository filter |
| `N` | Open / close Notifications |
| `1` | Filter: All Open PRs |
| `2` | Filter: Needs Attention |
| `3` | Filter: No Reviewer |
| `4` | Filter: Oldest PR |
| `5` | Filter: Stale Drafts |
| `↑ ↓` | Navigate PR cards |
| `Enter` | Open focused PR in new tab |
| `Esc` | Close panel / clear filters |
| `⌘ /` | Show shortcuts panel |

---

## Known limitations

GitHub's API imposes a few constraints this dashboard works within:

**30 PR cap per engineer**
GitHub's search API returns a maximum of 30 results per page. If an engineer has exactly 30 open PRs, a warning banner appears below the summary strip indicating there may be additional PRs not shown. In practice this is rare — most engineers don't have 30+ open PRs simultaneously — but worth knowing.

**No pagination workaround**
The 30-result limit is a hard cap on the `/search/issues` endpoint for unauthenticated and authenticated requests alike. The only way to get more would be to make multiple filtered queries (e.g. per repo), which would significantly increase API call volume and risk hitting rate limits.

**Rate limits**
GitHub allows 5,000 API requests per hour per authenticated user. The dashboard makes several calls per PR load (PR details + reviews + CI check runs). For a typical engineer with 5–10 open PRs this is well within limits, even with the 5-minute notification polling.

**Classic PAT expiry**
GitHub's API does not expose the expiry date of a classic PAT in any response header or body. Set a calendar reminder to regenerate your token before it expires. The dashboard will detect a 401 and prompt you immediately if it does expire.

**CI check run data**
Check run data (build passed/failed) requires the token to have access to the repository. PRs in organisations where your token doesn't have `repo` scope won't show CI results in notifications.

---

## Privacy & security

- Your GitHub token is stored only in your browser's **`localStorage`**
- The only network requests this app makes are directly to **`api.github.com`**
- No backend, no database, no analytics, no tracking
- Nothing is sent to any server other than GitHub
- All engineer data, settings, and preferences are stored locally in your browser

Use a short-lived classic PAT with `repo` + `read:org` scopes only. If the token expires or is revoked, the dashboard detects it and prompts you to update it in Settings.

---

## Contributing

Contributions are welcome. Here's how to get started:

### Reporting a bug

Open an issue with:
- A clear description of what went wrong
- Steps to reproduce it
- What you expected vs what actually happened
- Your browser and OS

### Suggesting a feature

Open an issue with the `enhancement` label. Describe the use case — what problem it solves and who it helps. Feature requests that work within the constraint of a single HTML file with no backend are most likely to be accepted.

### Submitting a pull request

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature-name`
3. Make your changes to `index.html`
4. Test in at least one Chromium-based browser and Firefox
5. Open a pull request with a clear description of what changed and why

### Code guidelines

- The entire app lives in a single `index.html` — keep it that way
- No npm, no build step, no external frameworks beyond what's already loaded via CDN (Inter font, JetBrains Mono, Tabler Icons)
- All JavaScript is vanilla ES2020+ — no TypeScript, no transpilation
- CSS uses custom properties (`--bg`, `--text`, etc.) for theming — add new colours through the variable system, not as hardcoded hex values
- New features should respect both light and dark themes
- All API calls go through the existing `ghFetch()` function — don't add raw `fetch()` calls to GitHub

### What's in scope

- Improvements to existing features
- New GitHub API signals (e.g. PR comments, CI details)
- UI/UX improvements
- Bug fixes
- Performance improvements to the API call pattern

### What's out of scope

- Adding a backend or server component
- External data sources beyond GitHub's API
- Breaking the single-file constraint

---

## Built by

[Rishi Pithadiya](https://github.com/rishiip) · Vibe Coded
