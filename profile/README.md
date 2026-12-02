<p align="center">
  <a href="https://rawrrr.io"><img src="https://github.com/rawrrr-io/.github/raw/main/profile/banner.png" alt="rawrrr.io, tiger feedback" width="640"></a>
</p>

<h3 align="center">Visitors tap the tiger. Issues land in your GitHub.</h3>

<p align="center">
  <a href="https://rawrrr.io"><b>Website</b></a> ·
  <a href="https://rawrrr.io/docs/">Docs</a> ·
  <a href="https://rawrrr.io/pricing/">Pricing</a> ·
  <a href="https://github.com/rawrrr-io/rawrrr">Claude Code plugin</a>
</p>

---

rawrrr.io puts a small pixel tiger in the corner of your site, app or online book. Visitors tap it,
say what is wrong on top of an automatic screenshot, and a clear, reproducible GitHub issue is filed
for them, with no GitHub account needed. An optional AI loop fixes what is safe and asks a person
about the rest.

### How it works

| | |
|---|---|
| 🐯 **Tell the tiger** | A visitor taps the tiger, marks the problem on the screenshot and writes a few words. AI helpers suggest what to add, so the report is complete the first time. |
| 📋 **An issue in your repo** | The report lands in your GitHub issues with the screenshot, the page, the browser and the "last moments" before it. On public repos the reporter previews the text and agrees first. |
| 🔧 **Fixed, with a person in charge** | Optionally, Claude Code with the rawrrr plugin triages, replies to the reporter, and opens pull requests for safe fixes. Anything risky waits for your decision. |

### Get started

In a Claude Code session in your project, say:

```text
integrate rawrrr using https://rawrrr.io/integrate.md
```

Claude installs the plugin, creates the rawrrr project for your repo, adds the snippet and describes
your app's screens for the tiger. It confirms the plan with you before creating anything. Or install
the plugin yourself:

```sh
claude plugin marketplace add rawrrr-io/rawrrr
claude plugin install rawrrr@rawrrr
```

then run `/rawrrr:integrate`. Changed your mind? `/rawrrr:disintegrate` takes it out again.

### Good to know

- **Your repo, your data.** Tickets are ordinary GitHub issues; screenshots and activity logs stay
  private attachments.
- **Your AI key.** The AI helpers run on your project's own Anthropic key; the widget works without it.
- **Free to start.** A free plan for small sites, and Pro free for open-source and non-commercial
  projects on request.

<sub>rawrrr.io, tiger feedback. A zengarden product.</sub>
