# Project timeline

[Expanded timeline](TIMELINE_EXPANDED.md) · [How I worked with AI](PROJECT_WORKFLOW.md) · [Curated source snapshots](CURATED_SNAPSHOTS.md)

| When in 2026 | What changed |
| --- | --- |
| September 11–13 | I started with a lab assignment to find and verify healthcare disruptions. I built an early AI-assisted research workflow, approved 122 source records across two governorates, and kept the Guide and the build separate. |
| September 14–25 | I made a workbook for human evidence review. A new version broke in Excel even after automated checks passed, so I kept the one I had tested myself. I moved the shared review workflow to a web pilot. |
| September 30–October 7 | After meeting Kenneth Bundy, I moved the build to Codex and brought the project into GitHub. I restored the review interface I wanted to keep, tested private drafts and Supervisor decisions, and reached a bounded hosted pilot. |
| October 8–30 | I chose to carry the lab’s existing article research into the new workflow. I kept exploratory work in a shared spreadsheet and used the website for incidents and evidence ready for review. I also worked through sign-in, evidence display, draft editing, and an ArcGIS export. |
| November 3–7 | Lab feedback led to independent review of proposed corrections, clearer draft and submission states, and improvements to assignments. Account administration gained a separate authentication check. |
| November 6–10 | I tested a second research engine that kept discovery and verification separate. A supervised benchmark found all nine reference leads and recovered eight episodes exactly. The test used Ukraine education cases. |
| November 11–12 | I put fact review, saved source evidence, and next research steps within easier reach and checked the deployed workflow. I then prepared the synthetic portfolio and verified its setup across Windows, Ubuntu, and macOS. |
| November 13 | I put **Change evidence label** inside fact review so researchers could ask a separate Supervisor to review how an excerpt relates to a finding without editing the finding itself. |
| November 16 | I added **Export Periodical Data** so the lab could read the shared findings and citations in one Excel sheet or use the ArcGIS CSV for mapping. |
| November 17 | I gave the lab **Simplified** and **Full Fact** reports, each with a **Verified Only** option and a **Verified and Unverified** option. I grouped the export options and packaged the verified ArcGIS event tables with the field schema needed to import them. |
| <a name="timeline-2026-11-20"></a>November 20 | I repaired the live workspace after concurrent reads began timing out. I reused the shared read projection, kept access checks and private drafts in place, and kept manual refresh available. I made **Continue draft** visible for a researcher's saved incident draft. |
| <a name="timeline-2026-12-02"></a>December 2 | I reproduced a lost reply after the workspace had saved an evidence submission once. Reloading tried to submit it as a new operation. I tested a fix that retries the original operation and keeps the remaining review and rationale private. I recorded the fix in development history. |
| <a name="timeline-2026-12-03"></a>December 3 | I released the saved-draft recovery fix to the live workspace and checked that sign-in was available. I tested submission recovery and competing edits with fictional data. |
| <a name="timeline-2026-12-04"></a>December 4 | I spread out automatic refreshes and removed repeated work from workspace page loads. I made it possible for waiting readers to share one snapshot rebuild after a failure. Eleven reads succeeded in a small live check. |

[Project story](PROJECT_STORY.md) · [Security and verification](SECURITY.md)
