---
title: 'The Role of Libraries in Supporting Reproducibility'
teaching: 15
exercises: 8
---

:::::::::::::::::::::::::::::::::::::: questions 

- What is the role of libraries in supporting reproducible research?
- How can library staff support researchers in improving reproducibility?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Describe how libraries support reproducible research
- Given a description of a researcher's request, recommend a specific check with its limit, and identify who is positioned to carry it out

::::::::::::::::::::::::::::::::::::::::::::::::

## Why Libraries?

The Tools episode matched workflow gaps to specific practices. This episode asks how a library can help put those improvements into practice, including who would carry out a check and what it would show.

Libraries are well positioned to support reproducible research: many library services that already exist (open access support, research data management, documentation guidance) map directly onto what reproducibility requires. For example, a funder now requiring a **data management plan** (a document describing how a project's data will be organized, stored, and shared) with a documented, shareable dataset is asking for exactly the kind of support research data services already provide for other reasons.

Existing library work in documentation, research data management, and scholarly communication can be an entry point for reproducibility support. For a particular request, the question is which task the library has agreed to support and who has the expertise, capacity, and authorized access to do it.

## How Libraries Support Reproducibility

The list below gives examples of possible services, not a checklist for an individual librarian or for every library. No single librarian is expected to do all of it, and none of it is off-limits to a librarian who has the skills, authorized access, and service mandate for it. Depending on expertise, access, and capacity, library staff can teach a practice, implement it directly, collaborate with the research team, or bring in a specialist to assess it. Library staff can help by:

- Raising awareness and offering training on reproducible research (a familiar entry point for many libraries, though designing good training is itself a real skill, not a trivial add-on)
- Supporting transparent research practices, including documenting methods, sharing data, and explaining analysis steps
- Helping researchers create clear, consistent documentation for all stages of a project
- Reviewing a project's documentation and workflow for clarity and completeness, so someone - the researcher's own team, or an appropriately skilled and authorized librarian - can rerun it later
- Advising on version control tools to track changes in code, data, or drafts of a research report, at whatever depth local skills support: pointing to a resource, troubleshooting hands-on, or referring to a research computing partner
- Directly comparing versions of a committed script to identify exactly what changed, or helping restore a documented computing environment from a recorded lockfile - concrete technical tasks some libraries take on themselves, where staff have the tools and training for it

::: challenge

## Which service applies? (~4 min)

Go back to an earlier point in Cool Access LA, before the team has organized its documentation. Dr. Torres emails you: "My interview recordings have to stay in a secure, IRB-approved system for privacy reasons, but my funder is now asking for a **reproducibility statement** (a description of what someone would need in order to check or rerun the work, including any access limits). I have my analysis scripts and some scattered notes, but nothing written up in a way someone else could follow, and I don't know where to start. What would you help me document first, and who would handle any decisions about access?"

Which of the services listed above would you reach for first? Write your answer as a short three-line note: what you know, what's missing, and the next action - including a specific check that would show whether the improvement helped, who would perform it, and what it would and wouldn't tell you.

::: solution

**What we know**: the interview recordings must stay in the secure, IRB-approved system; the funder wants a reproducibility statement; Dr. Torres already has scripts and notes, but says herself that nothing is written up yet.

**What's missing**: a documented account of the data processing and analysis steps, organized clearly enough for another approved team member to follow. The email names recordings, scripts, and notes; it does not yet establish whether all the necessary materials are present. Start by looking at what her scripts and notes already cover before assuming a gap; the missing piece may be organization and explanation, not content from scratch. "Reproducible" does not require the recordings to leave the secure system or become public - that's an openness question, not a reproducibility one.

**Next action**: start a documentation and workflow review with Dr. Torres - reading through what she has, then helping her fill in and organize the rest. Once a first version exists, the concrete check is: an authorized member of Dr. Torres's own team retraces one specific claim in the draft report - for example, the interview claim about walking to the library for air conditioning - through its approved excerpt and analytic note, recording where the explanation holds up and where it's still thin. That check shows whether the documentation is followable for *that* claim; it doesn't confirm the survey analysis is reproducible, which would need a separate rerun. Decisions about access to the restricted recordings stay with Dr. Torres's team and their IRB protocol.

:::

**Alternative scenario, same case** (use instead of the one above, not in addition - both fit the same four minutes): Dr. Torres's collaborator can't recreate the software setup needed to rerun the analysis on a new machine. What service or partner would you point them to, and what specific check would confirm whether it's fixed? Include who would perform the check, what it would show, and what it would still leave untested.

::: solution

Start by checking the setup instructions and recorded software versions - a missing dependency or an unrecorded version is often the actual cause, and that's a documentation gap you can help close. Where a librarian has the skills, the concrete check is comparing the recorded package versions (e.g. in a lockfile) against what's actually installed on the collaborator's machine, noting exactly which versions differ. That comparison shows whether the package versions you checked match the record. It does not show that the R version or other computing conditions match, and it does not confirm the analysis reproduces. Those need further checks and a rerun once the setup is fixed. If rebuilding the environment itself needs expertise beyond what's locally available, refer the researcher to research computing or an appropriate IT partner.

:::

:::

::: discussion

## Reflection (~4 min)

What is one area where you think libraries can make the biggest difference in supporting reproducible research? Given your own library's staffing and expertise, which of the areas above feel realistic to take on, and which would need new skills or partners?

**Possible answers**: awareness-raising and documentation support are realistic starting points for most libraries since they build on existing reference and instruction skills. How far a library can go with version-control or environment-management tasks varies a lot by staffing - some libraries have people who do this hands-on, others rely on training up existing staff or partnering with a research computing group. Neither is the "correct" level; the point is knowing which one describes your library. A complete answer names one specific task the learner's library could support and gives a reason based on expertise, capacity, or authorized access. Naming a partner or a service boundary is also a good answer when direct support is not available.

:::

## Back to the process from the Introduction

Recall the consultation flow from the Introduction: identify what needs checking, find the materials and decisions behind it, plan and attempt a scoped check, and agree a next action - whether the attempt was blocked by a gap or completed. The packet-connection and README questions, the Git scenario, the qualitative-auditability question, and the service-choice scenario practice parts of this process: identifying a gap, proposing an improvement, or planning a check. They do not ask you to perform the checks themselves.

```mermaid
flowchart TD
    accTitle: Librarian consultation flow
    accDescr: From a result or output that needs checking, through identifying its materials, planning and attempting a scoped check, to recording the outcome and agreeing a next action - whether or not the check was blocked by a gap.
    A["What result or output needs checking?"]
    A --> B["Identify the materials and decisions behind it"]
    B --> C["Plan a scoped check: rerun a computation, compare versions, or trace evidence to an interpretation"]
    C --> D["Attempt the check with the access and information available"]
    D -->|Blocked by a gap| E["Record the specific gap and recommend an improvement, with an owner"]
    D -->|Completed| F["Record what it showed - a match, a discrepancy, or a partial result"]
    E --> G["Agree the next action"]
    F --> G
```

*The same librarian consultation flow from the Introduction. Which parts a library takes on varies by staffing and expertise, not a fixed division of labor: some libraries mainly help identify materials and plan a check; others, with the right skills and access, also attempt the check itself. What matters is agreeing who does what for a given request - the same judgment call this episode's exercises asked you to make.*

::: callout
### Text equivalent of the diagram above

1. Start: what result or output needs checking?
2. Identify the materials and decisions that support it.
3. Plan a scoped check - for example, rerunning a computation, comparing versions, or tracing evidence back to an interpretation. Full traceability isn't required before attempting a limited check.
4. Attempt the check with the access and information actually available.
5. If the attempt is blocked by a gap: record exactly what's missing and recommend a specific improvement, with an owner.
   If the attempt is completed: record what it showed - a match, a discrepancy, or a partial result. Completing a check doesn't automatically mean it succeeded.
6. End: agree the next action, based on what's known so far.
:::

::: keypoints

- Libraries are natural partners in supporting open and reproducible research, because much of the required support already exists as library services under other names
- Library support for reproducibility ranges from familiar entry points (awareness, documentation) to more specialized, technical services (version control, environment comparisons) - which level a given library offers depends on staffing and expertise, not a fixed rule about what librarians do or don't do
- For each request, agree on a specific check, who can carry it out, and what its result would and would not establish. A scoped check does not make the library responsible for the research conclusions
- Reproducibility support builds on existing library expertise in research data and scholarly communication

:::
