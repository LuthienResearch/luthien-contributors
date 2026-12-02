# Luthien contributors Q&A + onboarding - 2026-11-30 10:00am PT

## Attendees

- **[Scott Wofford](https://www.linkedin.com/in/scottwofford)** (Luthien): CEO, facilitator → attended
- **[Allister Lundberg](https://www.linkedin.com/in/allisterlundberg/)** (Luthien): core team, project 10 owner → attended
- **[Matt Broerman](https://www.linkedin.com/in/matthew-broerman-1bbb702b7/)** (Luthien): core team, project 11 owner → attended
- **[Enisa Ismaili](https://www.linkedin.com/in/enisaismaili/)** (Luthien): technical programs, contributor onboarding → attended
- **[Renata Millet](https://www.linkedin.com/in/renatamillet)** (Luthien): ops setup → attended
- **[Byron Tomes](https://www.linkedin.com/in/byron-tomes-b086961a/)** (Luthien): core team, projects 3 and 4 owner → did not attend
- **[Jackson W. Hurley](https://minerval.ai/)** (Minerval): builds Minerval, project 9 owner → attended
- **[Luke Whitestone](https://www.linkedin.com/in/luke-whitestone-721a8327)** (Microsoft): software engineer, project 13 owner → attended
- **[Vainateya Rangaraju](https://www.linkedin.com/in/vainateya-rangaraju)** (Luthien contributor): project 15 owner → attended
- **[Sarthak Siddha](https://www.linkedin.com/in/sarthak-siddha)** (Luthien contributor): cybersecurity, project 4 → attended
- **[Jeremias Ferrao](https://www.linkedin.com/in/jeremias-lino-ferrao/)** (Luthien contributor, new): open-weight monitors → attended
- **[Paul Chelarescu](https://www.linkedin.com/in/paul-chelarescu)** (Luthien contributor): ML engineer at a venture capital fund → attended
- **[Dan Alexander](https://www.linkedin.com/in/dan-alex)** (Luthien contributor): economics and data science, project 14 → attended
- **[Carly Gundy](https://www.linkedin.com/in/carly-gundy-b707429b)** (Luthien contributor, new): DevOps and cybersecurity → attended
- **[Deneille Guiseppi](https://www.linkedin.com/in/deneille-guiseppi)** (Luthien contributor): software engineer → attended
- **[Ivan Lewis](https://www.linkedin.com/in/ivanl99)** (Luthien contributor, new): building a civic transparency meeting platform → attended
- **[Evan Bright](https://www.linkedin.com/in/evanabright)** (Luthien contributor): Berkeley master's student, strategy and marketing → attended

## Goal

Onboard the new contributors on the call (Carly Gundy, Jeremias Ferrao and Ivan Lewis) and, in the words of the agenda's meeting objective, "[m]ake progress toward unblocking contributors to help with Luthien’s AI safety open-source software projects so they can ship working software that our users value, early and often, and change course quickly as we learn".

## Sources

**Transcript:** [2026-11-30_luthien-contributors-qa-onboarding.md](../../../transcripts/2026-11-30_luthien-contributors-qa-onboarding.md), merged from the Gemini transcript and Scott's Plaud recording. Quotes below drop filler words (um, uh, like). The recording starts at 9:59am PT; the last timestamped section starts at 00:45:02 and holds the closing remarks (Gemini's capture runs on to 00:58:01).\
**Topics doc:** [Luthien Project Briefs, "mtg agendas" tab, Mon Nov 30 section](https://docs.google.com/document/d/1RYgVMUhNh_3Wpkapg-8WHlj1hJdbxa1aGzlCpRHyWoc/edit?tab=t.f4fjtd4boxkr)\
**Recording:** [Recording](https://drive.google.com/file/d/1l9trQ-nq80VthcBKeAUPGTiazHgwyw8M/view)  ·  **Notes by Gemini:** [Notes by Gemini](https://docs.google.com/document/d/11cp_IgrfvNyh34k_yeZHbsDTOSxD2SrvpuniIMw4Sn0/edit)

## **Luthien contributors Q&A + onboarding: Key Takeaways & Action Items**

Mon, Nov 30, 2026 | Attendees: Scott Wofford, Allister Lundberg, Matt Broerman, Enisa Ismaili, Renata Millet, Jackson W. Hurley, Luke Whitestone, Vainateya Rangaraju, Sarthak Siddha, Jeremias Ferrao, Paul Chelarescu, Dan Alexander, Carly Gundy, Deneille Guiseppi, Ivan Lewis, Evan Bright

### Key Takeaways

1. **Contributors shared their projects and availability, and Scott asked new contributors to join a project or start their own.**\
&emsp;a. Projects: Matt on harness red-teaming (project 11); Vainateya on project 15, while also building Orbit, an open-source toolkit for multi-agent evals; Sarthak on project 4; Luke on [asexec](https://github.com/lwhitestone/asexec) ("As Executed"), "a cryptographic verification tool for verifying AI claims and evals", plus covert harms (project 10) with Allister; Jeremias on open-weight, open-source monitors ([Gleipnir](https://jazhyc.github.io/gleipnir-monitor/)), to "make monitoring as cheap and efficient as possible while matching the Pareto frontier".\
&emsp;b. Availability: Paul is "utterly squeezed right now" and expects the second half of December to be "much easier"; Sarthak: "December I'm hoping to put in more time"; Jeremias moves to Berkeley early next year to start MATS.\
&emsp;c. Carly and Deneille are still looking for a first project. Scott's ask: "skim through all these project briefs and decide whether you prefer to contribute to an existing project or write your own".

2. **Jackson asked everyone to test Minerval, including a version he is building for embedded evaluators.**\
&emsp;a. "I'm looking for users and testers of everything ... provide feedback because that's the thing that is most helpful at this point." It is live at [minerval.ai](https://minerval.ai/).\
&emsp;b. The embedded-evaluator version is meant to "see all the alignment and safety claims that matter and be able to check them all for every model".\
&emsp;c. Ivan found Minerval outside of Luthien: "Everybody that I've seen I've shown it to loves it."\
&emsp;d. Allister asked everyone to try his [Minerval challenge](https://seattleaisafety.slack.com/archives/C0APTJLNWN6/p1795581456760419) and reply in that #luthien-contributors thread; Ivan joined it by the end of the call.

3. **Paul reports that his multi-agent setup repeatedly loses his intent, and he agreed to share the setup with the team.**\
&emsp;a. "even when I do set up agents with specific roles and I set them specific memory stores they end up ignoring their memory stores when they talk to each other"; he is unsure whether the cause is "the limitations of attention or if it's just context rot".\
&emsp;b. He wants to build "a just transparent neutral eval tool for anybody to use", without firm promises while he is busy.\
&emsp;c. He agreed to a 10 to 15 minute video walkthrough, "as long as it's anonymized and generalized" (action 4), and to a Slack thread broken out by topic.\
&emsp;d. Scott linked it to Redwood's podcast on OpenAI's disclosed monitoring setup and wants to try "a poor man's version of this". Luke added related links under Paul's row in the agenda doc.

4. **Scott answered last call's auditor-feedback question with two strategies, with Enisa leading the second.**\
&emsp;a. Strategy 1 uses the team's networks, because "there aren't that many frontier AI embedded evaluators on the planet".\
&emsp;b. Strategy 2 follows Learn More Faster (Michael Margolis, GV): "Enisa is going to be leading the charge here on the implementation but I'm going to be running the first few user feedback sessions."\
&emsp;c. Scott's view: user experience research is a field AI safety is "completely unaware of and even if they were aware of it underutilized".\
&emsp;d. Details are in [Luthien User Feedback Mechanisms](https://docs.google.com/document/d/1V_4cf5C3OKkEaPkhhwcYCZ-TBGGFwNJw3gOWVzF4GEY/edit), which ends with notes from a call with embedded evaluators. Scott shared it with the contributors alias during the call and asked anyone without access to say so in Slack.

5. **Allister expects standing Wednesday access to FAR Labs and will use it for strategy 1.**\
&emsp;a. "I'm still waiting for official approval but I got unofficial approval that we can go I can go at least every Wednesday going forwards."\
&emsp;b. Asked by Luke how this fits the feedback strategies: "it's going to fit into the number one", using FAR Labs "to then find specific people at METR".\
&emsp;c. Allister and Luke already have a separate meeting set up on FAR.AI auditor feedback (Luke's project 10 question).

6. **Project answers from the agenda doc: project 5 is not a priority, project 2 starts with existing tooling, and project 11's proxy needs testing.**\
&emsp;a. Project 5 (Carly's question): Allister said "This is not a priority at the moment", noting that newer initiatives such as Nvidia's started after he wrote it; he offered Carly an offline chat.\
&emsp;b. Project 2 (Carly): "the answer is both. Starting with existing tooling." Scott described it as a "short-term scrappy" landscape analysis that is not active yet because he has not had time, and offered a call to anyone keen on it.\
&emsp;c. Project 11, harness v2 (Carly): Matt described the proxy as "a filtering mechanism that sort of stands between the agent harness and the model calls", built on the Inspect agent bridge and "very sketchily built"; he wants help "in the next I don't know six weeks or maybe even two weeks".\
&emsp;d. Not reached: Sarthak's request to check project 4's threat-model stages with someone who has done audits or incident response (his questions are in the agenda doc). The Top Uncertainties and Blockers tables were still empty on Dec 1.

7. **Scott proposed an 80/20 for auditor tooling: simulate a human working with or without AI on the evidence in a GitHub repo.**\
&emsp;a. This answered Jackson's agenda question on simulating the embedded-evaluator setup: "What tools and evidence do they expect to have access to and how will they connect to it?"\
&emsp;b. Scott: "A lot of the failures don't have to do with auditors specifically." He expects skill at helping humans use AI on large amounts of data to "transfer quite well to auditors", with auditor-specific features added later.\
&emsp;c. Jackson had not read project 2 in detail, so Scott will set up a meeting (action 3).

8. **Ivan asked how Luthien runs its meetings; Scott said the contributors repo exists so new people can start without him repeating himself.**\
&emsp;a. "I meet someone tomorrow who wants to contribute but I don't want to repeat myself I would like it easier for that person to just dive right in and get to work."\
&emsp;b. The model comes from Scott's meeting facilitation at Amazon and the surgical team in The Mythical Man-Month; for exploratory work, "transparency and sharing context is useful because all of us have different context."\
&emsp;c. Ivan's platform pairs meeting transcripts and video with speaker attribution. He sees parallels in roles, permissions and redaction, and asked people to post meeting pain points in the less painful meetings channel: "Those are kind of use cases and almost requirements".\
&emsp;d. Everyone on the call should have write access to luthien-contributors; Scott asked for GitHub profile links in the agenda doc so he can send invites (action 1).

### Action Items

1. Invite attendees who list a GitHub profile in the agenda doc to luthien-contributors, and to private repos where relevant, if they do not have write access yet (Owner: Scott, ETA: TBD). Scott: "a link to your GitHub profile is really helpful because then I will be able to invite you" (00:05:55). DONE Dec 1, 2026: invites sent to Carly, Jeremias, Renata, Jackson and Ivan; every other attendee already had write access or a pending invite.
2. Add Paul to Vainateya's project 15 (Owner: Scott, ETA: TBD). Scott: "I'll add you to Vinnie's project" (00:17:41). DONE Nov 30, 2026: Scott added Paul to the project 15 Slack channel.
3. Set up a meeting with Jackson on simulating a human working with or without AI on evidence in a GitHub repo, the project 2 80/20 (Owner: Scott, ETA: TBD). Scott: "I will write myself a note that to set up a meeting on this" (00:38:31). DONE Dec 1, 2026: covered in the discussion topics for the Dec 2 Luthien/Minerval meeting with Jackson.
4. Record a 10 to 15 minute video walkthrough of the multi-agent setup, anonymized and generalized, and share it with contributors (Owner: Paul, ETA: TBD). Paul: "I can certainly do that" (00:16:39). Paul expects more time in the second half of December.
5. Set up the offline chat with Carly about project 5 (Owner: Allister, ETA: TBD). Allister: "I can chat more if you want to offline"; Carly: "Yeah, that'd be great" (00:27:06).
