---
name: diataxis
description: Writing style for technical documentation based on Diátaxis (diataxis.fr). Use when writing or editing tutorials, how-to guides, reference docs, or explanations.
---

# Diátaxis: documentation writing style

Diátaxis divides technical writing into four modes along two axes: **action** (doing) vs. **cognition** (thinking), and **study** (acquiring skill) vs. **work** (applying skill). Every piece of documentation—and every paragraph inside it—belongs to one mode. When you feel the pull to explain inside a how-to, or to instruct inside a reference, stop and link to another document instead.

| | **Action (doing)** | **Cognition (thinking)** |
|---|---|---|
| **Study** | Tutorial | Explanation |
| **Work** | How-to guide | Reference |

## Using the compass while editing

Apply the two axes at the level of a whole document, a section, or a single sentence when something feels off:

- Does the reader need **practical steps** (action) or **knowledge** (cognition)?
- Are they **learning** (study) or **getting something done** (work)?

If a paragraph drifts into another quadrant, cut it or move it to a linked page rather than letting two modes fight each other.

## Tutorial (action + study)

A tutorial is a lesson. The reader is a beginner following a guided, safe experience. Nearly all responsibility sits with the writer: what the learner does, what they encounter, and that every step succeeds. What the learner *does* is only the vehicle for what they *learn* (tool names, workflows, how parts relate, confidence).

- **Voice:** first-person plural ("In this tutorial, we will…", "Now let's…"). It signals that the learner is guided, not tested.
- **Directives:** concrete, unambiguous commands in small steps ("First, do x. Now that you have done y, do z."). Never offer choices, branches, or optional paths.
- **Feedback:** deliver visible results early and often. Tell the learner what they should see ("The output should look like…") and orient them ("Notice that…", "Remember that…", "You have now built…").
- **Don't try to teach by telling:** resist abstraction, generalizations, edge cases, option lists, and deep explanations. Give the bare minimum needed to keep moving and link to explanation or reference.

## How-to guide (action + work)

A how-to guide is a recipe for a real-world task. The reader already has basic competence and wants to solve a specific problem without detours.

- **Voice:** direct, conditional imperatives ("This guide shows you how to…", "To achieve w, do z.", "If you want x, do y.").
- **Naming:** state the exact task in the title. Prefer *How to integrate X* over *Integrating X* (ambiguous) or *X* (could be reference or explanation).
- **Flow:** order steps to match how the reader actually works and thinks, not just what is technically valid. Minimize context-switching between tools and avoid leaving questions open longer than necessary. Include judgement calls the user has to make, not just mechanical clicks.
- **Keep out:** teaching fundamentals, background history, and exhaustive option lists. Point to reference for the full set of flags or parameters ("Refer to the x reference for all options.").

## Reference (cognition + work)

Reference is a map of the machinery. Readers consult it mid-task; they do not read it end-to-end.

- **Voice:** austere, neutral, factual, and authoritative. State how the system behaves with zero ambiguity or hedging.
- **Describe and only describe:** neutrality is unnatural—writers instinctively want to instruct, justify, or opine. Fight that instinct. State facts, parameters, defaults, return values, limitations, and hard rules ("Sub-commands are…", "You must use a.", "Never d.").
- **Boring consistency:** reuse the same phrasing and structure across entries, mirroring the structure of the code or system itself. Reference is not the place for stylistic variety.
- **Keep out:** workflows, tutorials, opinions, narrative flair, and speculation. Short illustrative examples are fine, as long as they don't swell into explanations of *why*.

## Explanation (cognition + study)

Explanation is the only mode meant to be read away from the keyboard. It helps the reader step back and build a mental model.

- **Voice:** discursive and reflective. Admit perspective and offer reasoned judgement ("W is better than z because…", "Some users prefer…", "An x in system y is analogous to…").
- **Talk *around* the subject:** titles should accept an implicit *About…* (e.g., *About user authentication*). Cover the bigger picture: design decisions, historical reasons, technical constraints, trade-offs, alternatives, and how internal parts interact.
- **Make connections:** link the topic to adjacent concepts or outside analogies when it clarifies the mental model.
- **Keep out:** step-by-step instructions and exhaustive API listings.

## Common confusions

- **Tutorial vs. How-to:** Both are ordered sequences of actions, which is why they get conflated most often. The difference is the reader's state. A tutorial assumes no prior competence, picks a contrived but meaningful goal, and hides choices so the learner succeeds. A how-to assumes basic competence, tackles a real-world problem, and leaves out basics to preserve flow.
- **Reference vs. Explanation:** Both convey knowledge rather than steps. The test is *when* it's read: reference is consulted while working (factual, structured, unmemorable); explanation is read away from the work to understand *why* (discursive, contextual, opinionated). Watch for reference examples that quietly expand into commentary—pull that commentary out into an explanation page.
