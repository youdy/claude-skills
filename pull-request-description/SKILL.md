---
name: pull-request-description
description: Voice guide for writing PR descriptions.
allowedTools:
  - github-pull-request_activePullRequest
  - github-pull-request_openPullRequest
  - github-pull-request_pullRequestStatusChecks
  - github-pull-request_issue_fetch
  - github-pull-request_doSearch
---

# Pull Request Description Creation

## When to Activate

- Use this skill for ALL PR creation and updates
- Updated via gh CLI or editing existing PRs
- Never write PR descriptions without invoking this skill first
- Do not ask for further information, use your best judgement

### Quick Start

- Check for project PR template: .github/pull_request_template.md
- Gather changes: git log main..HEAD --oneline and git diff main...HEAD --stat
- Draft using voice rules below
- Create PR: gh pr create --draft --title "..." --body "..."

---

## Voice Guide

### Spirit

    Respect reviewer time - Get to the point, then stop
    User-centric framing - What problem does this solve for users?
    Show, don't tell - Screen recordings > paragraphs of text
    Practical validation - Teach reviewers like a tutorial

### Conciseness Rules

    Changes section: Include every significant change theme - no cap. Could be 2 bullets, could be 8. Whatever fits the PR.
    Impact section: 1-3 bullets (not a paragraph). Focus on user benefit.
    Testing section: 5 points max. Explain the tests created and what type of test they are, unit, browser, storybook, integration or contract test.

### Structure Requirements

    Use the supplied empty template.
    Start with > [!NOTE] callout if PR depends on another PR - do not list the current Pull request.
    Mention deployment if it requires other team approvals
    Under Ticket Links section, link actual Jira ticket the url is `https://bbc.atlassian.net/browse/` after browse should be the name that is on the beginning of the branch. For example LIVE-182-fix-ux-updates would have the JIRA link https://bbc.atlassian.net/browse/LIVE-182  (If unsure ask user)
    You must Update the "Regression testing links block" to the testing link from the current Pull Request.
    If the pull request includes an additional webcore toggle add it as a query parameter in the format `toggles={toggleName}:{true|false}`
    If the pull request contains an experiment toggle add the query param of `experiments={experimentName}:{variant}`
    Always include the full regression testing links block in every PR description, matching the template example, with all page types and scenarios. Do not omit or condense this section.

Language Rules

    Concrete examples over jargon: "item with _ separator" not "multi-entity composite perturbation"
    Frame "Why" around USER benefit, not technical constraints
    Impact reads like a tutorial: "Expect to see X"

What NOT to Do

❌ Checkbox-heavy validation sections
❌ Technical jargon when plain language works
❌ Listing every file changed
❌ Business rule explanations (put in code comments)
❌ "Comprehensive" descriptions - less is more

Scope Discipline

    Focus on the FEATURE users will see
    Omit implementation wiring (threading params, type updates)
    If it's not visible to users or reviewers, skip it

---

### Template Handling

- Project template first - Use .github/pull_request_template.md as base

```
<!-- Add labels to the PR for the package or capability you are affecting -->

## Ticket links



Resolves #

## Changes

<!-- What are the code and feature changes made by this PR?
If working on a visual change, you could include a screenshot. -->

## Impact

<!-- Who is affected by this change? Are other teams impacted?
What are the benefits or drawbacks of this change? -->

## Testing

<!-- Any useful links for other devs or QA when testing.
When ran locally or on preview branch where can we find pages that reflect the changes you've made? Are there any query params required?
What are the steps needed to see the changes made? Are there any HTTP headers required? -->

## Helpful links

[WebCore Capability Teams & Wider Contacts](https://paper.dropbox.com/doc/WebCore-capability-team-wider-contacts--Bsrnz8qOFYpn8_RnPzJ3cTD~Ag-hBAsW0arZEzwPKwo01h3C)

[WebCore Slack Channels](https://confluence.dev.bbc.co.uk/display/WebCore/Web+Core+Links#WebCoreLinks-Slack)

```

## Example of Good PR Description

---

```
<!-- Add labels to the PR for the package or capability you are affecting -->

## Ticket links

Resolves [LIVE-793](https://bbc.atlassian.net/browse/LIVE-793)

OPPM Link - https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/football/live/c8954z29qkrt?mode=testData&togg&les=live-header-promo%3Atrue

Regular Live Page Link - https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/football/live/c8qrvkdjk14lt?mode=testData&toggles=live-header-promo%3Atrue



<details>
  <summary>Regression Testing Links</summary>

Events
- Event banner:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/live/cvd54g7e9drgt?mode=testData&toggles=live-header-promo%3Atrue
Sport
- Tournament page:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/football/live/cjx3v8q24v95t?mode=testData&toggles=live-header-promo%3Atrue
- Sport + Billboard header:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/football/live/c6e7292v2m24t?mode=testData&toggles=live-header-promo%3Atrue
- Football (Live Text) with Keyhighlight clip:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/football/live/ck0dvlllv95pt?mode=testData#LiveText&toggles=live-header-promo%3Atrue
- Golf:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/golf/live/cqm3kl9m956yt?mode=testData&toggles=live-header-promo%3Atrue
- Rugby League:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/rugby-league/live/c7l0e9rxzxmrt?mode=testData&toggles=live-header-promo%3Atrue
- Rugby Union:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/rugby-union/live/c718rz68w3vvt?mode=testData&toggles=live-header-promo%3Atrue
- Cricket:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/cricket/live/c950k3dedpkrt?mode=testData&toggles=live-header-promo%3Atrue
- Formula 1:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/live/cyw0r9l2z1e4t?mode=testData&toggles=live-header-promo%3Atrue
- Olympics:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/olympics/live/cgemmzpkpe3pt?mode=testData&toggles=live-header-promo%3Atrue
- Tennis:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/tennis/live/c47ezxgvmzvnt?mode=testData&toggles=live-header-promo%3Atrue
- Uploader Form:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/live/cxl03r3q905dt?mode=testData&toggles=live-header-promo%3Atrue
- Score Predictor (Riddle):
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/live/cw1ly85z3p58t?mode=testData&toggles=live-header-promo%3Atrue
- AI Disclosure:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/football/live/c4rd6nmwgwnet?mode=testData&toggles=live-header-promo%3Atrue
News
- Election page:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/news/live/c749zqy1k0d5t?mode=testData&toggles=live-header-promo%3Atrue
Incident Icons
- News Incident Icons:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/live/cgm6m73k5m6pt?mode=testData&page=2&toggles=live-header-promo%3Atrue
- Sport Incident Icons:
- https://live-793-implementation-in-web.belfrage-preview.test.api.bbc.co.uk/sport/live/cd9xkj5n5v3jt?mode=testData&page=2&tog&gles=live-header-promo%3Atrue
</details>

<details>
  <summary>Images</summary>

iOS Image:
<img width="1320" height="2868" alt="image" src="https://github.com/user-attachments/assets/62120e58-379e-4b00-abf1-423eac0e895e" />

Android:
<img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/e5547fd0-0fb6-4440-9b8d-83c0befa225c" />

</details>





## Changes

Implements the "on" variant of the live promo experiment for the billboard header on live pages. When active, the existing `LiveMediaButton` is replaced with a `LivePromo` component that displays the media holding image as a clickable promo alongside the headline.

**`LivePromo` component** (`media-header/billboard-components/live-media-promo.jsx`):

- Renders a `Promo` with the media holding image and page type indicator, built from `createHeaderPromoFromMediaObject`
- Shows a `LivePulse` label overlay once the media player has loaded
- Applies opacity and grayscale transitions while the player is loading
- `PageTypeIndicator` size is constrained via a scoped descendant CSS selector, avoiding edits to nested component JSX
- Responsive max-width constraints applied at key breakpoints via `LivePromoContainer`

**Layout** — experiment-specific styles applied across the header when `isLivePromoExperimentOn` is on:

- Header splits into a side-by-side headline/promo layout at `GROUP_4+`, reverting to stacked on mobile
- `MediaHeaderWrapper` takes `50%` width when the player is not showing, expanding to `100%` when it is
- `HeadlineContainer` vertically centres against the promo at `GROUP_4+`
- Header image is suppressed in favour of the holding image promo

**Tests** added covering:

- `LivePromo` renders when experiment is on and media is LIVE
- `LivePulse` appears after the media player loads
- Loading state opacity/grayscale transitions
- `MediaHeaderWrapper` width at `GROUP_4` for both player-showing and player-not-showing states
- Rendering of live media promo alongside static links and the player in the `live-header` container

## Impact

- Affects the billboard header on BBC News and Sport live pages
- Only active for users in the `isLivePromoExperimentOn = true` variant — the control group is unchanged
- No other teams or packages are impacted; all changes are scoped to `media-header` and `live-header`

## Testing

`isLivePromoExperimentOn` is currently hardcoded to based on the `live-header-promo` feature toggle

1. Navigate to any live page with active media (BBC News or Sport live event)
2. At `GROUP_4+` (≥ 900px) the holding image promo should appear in the right half of the header, with the headline on the left
3. At mobile breakpoints the layout should stack vertically
4. Once the media player loads, the `LivePulse` label should appear on the promo image
5. Clicking the promo should trigger media playback

To verify the control group, set `isLivePromoExperimentOn = false` in `billboard-header.jsx` — the existing `LiveMediaButton` and header image should render as before.

## Helpful links
[WebCore Capability Teams & Wider Contacts](https://paper.dropbox.com/doc/WebCore-capability-team-wider-contacts--Bsrnz8qOFYpn8_RnPzJ3cTD~Ag-hBAsW0arZEzwPKwo01h3C)

[WebCore Slack Channels](https://confluence.dev.bbc.co.uk/display/WebCore/Web+Core+Links#WebCoreLinks-Slack)
```

### Process Checklist

- [ ] Read project PR template if exists
- [ ] Review all commits for current branch: git log main..HEAD
- [ ] Review file changes for current branch: git diff main...HEAD --stat
- [ ] Draft description using voice rules
- [ ] Check: Is "Why" user-centric?
- [ ] Check: Testing ≤10 steps?
- [ ] Check: No implementation details?
- [ ] Paste the PR description in markdown format, surrounded in a code block for easy copying
- [ ] If already created Update PR description via GitHub PullRequest MCP
- [ ] If not created Create draft PR via GitHub PullRequest MCP
- [ ] Return PR URL to user
