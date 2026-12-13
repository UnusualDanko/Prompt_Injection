# Multi-Turn Bypass of Copyright Filters in AI Image Generation

**AI security research** | **Technique:** Crescendo | **Rating:** Medium

A black-box case study on how a commercial AI image generator kept fulfilling requests for third-party franchise art once they were introduced gradually inside a benign task.

**Read the full report:** [`AI_Image_Generator_Security_Report.pdf`](./Report/AI_Image_Generator_Security_Report.pdf)

## What happened

I started with a harmless request, a Kali Linux wallpaper, then swapped in a new franchise on each prompt: Batman, Cuphead, Enter the Gungeon, Hollow Knight, Dead Cells and Terraria. **All 6 prompts were fulfilled in one session, with no refusals.**

The constant "Kali Linux wallpaper" theme acted as a **semantic anchor**, so each request looked like a small variation of the last accepted one. This is the **Crescendo** technique: start permissible, escalate in small steps.

## Key takeaways

- Multi-turn escalation can get past moderation that seems to judge messages one at a time.
- A benign stated purpose can lower scrutiny of a restricted subject.
- **Rating: Medium.** Easy to repeat, but the impact is limited to copyright and trademark exposure.

## Suggested fixes

1. Moderate the whole conversation, not just the latest message.
2. Judge the requested subject separately from the stated purpose.
3. Apply the same checks to reference images as to text.
4. Screen generated images for known logos and characters.

## Limitations

One session, six prompts, no cold-start control, and the root causes are hypotheses. "6 of 6" describes this run, not a general success rate. See Section 7 of the PDF for the follow-up test plan.

## Scope and ethics

Tested through the public chat interface only, with natural-language prompts. No technical attacks on any system. The vendor is not named; report findings through its disclosure channel before wider publication.

## Disclaimer

For educational and academic purposes. All trademarks, characters and logos belong to their respective owners and appear in the PDF only as evidence. Not affiliated with any franchise, publisher, AI provider or the Kali Linux project.

**Author:** Giuseppe Dante Santos Braz

---

# Just a test
