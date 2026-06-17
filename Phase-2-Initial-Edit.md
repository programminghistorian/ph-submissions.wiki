---

Contents of this page:
- [Overview](#overview)
- [Editorial Considerations](#editorial-considerations)
- [Difficulty Matrix](#difficulty-matrix)

---


## Overview

| Who is responsible?                     | Expected timeframe                |   Process & activities               |
| -------------------------------- | ------------------------------ | ------------------------------  |
| Editor | 30 days | <ul><li>Editor reads the submission, considering how well it meets our journal’s ambitions of **openness**, **global access**, **multilingualism** and **sustainability.**</li><li>Editor considers the lesson’s level of **difficulty** against our [matrix](#difficulty-matrix)</li><li>Editor shares initial feedback as a comment in the GitHub issue, anchoring specific comments to sections or paragraphs (referring to numbers at the right margin of the lesson preview) to support the Author’s/Translator’s revisions in Phase 3.</li></ul>


The considerations outlined below are intended as prompts for editorial reflection rather than a checklist. While editors may find it useful to assess whether a lesson addresses particular issues, the purpose of initial feedback is not simply to record compliance with our publishing criteria.

We encourage editors to engage with the lesson as a reader and identify opportunities for improvement. A strong initial feedback comment should explain how the lesson currently supports (or could more effectively support) our ambitions for openness, global access, multilingualism, and sustainability. Editors have an opportunity to provide constructive observations and suggestions that help authors/translators strengthen their draft.

For example, an editor might suggest where open-source alternatives for proprietary software could be introduced, or where the rationale for selecting a particular tool could be clarified. An editor might identify specific places where technical steps could be explained more clearly, or comment on the how the writing might be adjusted to suit the intended reading audience's level of experience.

The goal of feedback at the Initial Edit phase is to help authors/translators develop their work. Editors do not need to identify every possible issue, nor are they expected to produce a comprehensive review at this stage. But we are seeking thoughtful engagement with the lesson's content and audience, and feedback highlighting the most significant ways in which the draft could better reflect the _Programming Historian_'s values to improve its usefulness for readers. 


## Editorial Considerations

| Key considerations:                      | |
| -------------------------------- | ------------------------------ | 
| **Openness**                         | <ul><li>Does this lesson centre open source software, open programming languages, and open access datasets? If the method involves any proprietary software or commercial tools, we strongly recommend authors present these alongside open source alternatives, and cost-free options.</li> |  |
| **Global access**                    | <ul><li>Does this lesson outline technical prerequisites clearly, and consider potential limitations of access to methods, software or tools? Remind authors that our readers work with different operating systems and have varying computational resources.</li> <li>Is accessibility embedded within lesson? Our readership have different abilities, and varying access needs. Directive language should avoid using sight as a metaphor for understanding; visuals, plots, and graphs must be accompanied by concise captions, and `alt-text`; tabular data and code must be provided in Markdown and raw form.</li>  |  |
| **Multilingualism**                  | <ul><li>Has the author chosen methods, tools, and datasets that can be applied or adapted for use in languages other than English? Our strong preference is to publish lessons that will be practicable in multilingual research-contexts, and future translation.</li> <li>If this is a translation, has this author attempted to localise their translation by replacing datasets or case study examples with materials in the translation language to improve usability for the new audience?</li> <li>If this is a translation _to English_, encourage the author to keep non-English datasets and case study examples in place, to help our Anglophone communities learn to work with multilingual data and research materials.</li> |  |
| **Sustainability**                   | <ul><li>Does this lesson successfully prioritise reflections, contextual discussions and overviews of practical steps over click-by-click instructions? This emphasis helps to ensure lessons remain useful beyond present-day graphical user interfaces and current software versions. Encourage authors to anticipate challenges readers may face, and guide troubleshooting.</li> <li>Does the author specify which computational environment, programming languages, packages and software versions the lesson has been developed for and tested within?</li> <li>Ask authors to include clear citations to case study sources, datasets, and software.</li> |  |


## Difficulty Matrix

How does _Programming Historian_ define difficulty? 

When assigning lesson **difficulty**, it is useful to consider: how much **prerequisite knowledge** is expected; whether and how **specialist or technical terms** are used and defined; the relative complexity of **install and set-up**; whether **trouble-shooting steps** are included, outlined, or referenced; where and how **knowledge beyond the lesson's scope** can be learned (through existing *Programming Historian* lessons, other written documentation), or whether applied experience is necessary.

- Prerequisite knowledge
- Handling of specialist/technical terms
- Complexity of install and set-up
- Support for troubleshooting
- Guidance for further learning (towards or beyond the lesson)

| Level        | Description                                                                                                                                                                                                                                                                                      |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Beginner** | - No prior knowledge required<br> - All steps are clearly defined<br> - Specialist or technical terms are defined<br> - Software packages are easy to install (no “known issues”)<br> - Challenges that readers might encounter are anticipated, and clear trouble-shooting steps are included<br> - Further Programming Historian lessons (or external resources) for advancing new skills may be referenced |
| **Intermediate** | - Some prior knowledge is required<br> - Existing Programming Historian lessons (or external resources) to empower less experienced readers to gain that knowledge are identified<br> - Key steps are defined, all steps are outlined<br> - Specialist or technical terms established by `beginner` lessons are used in context, while any new terms are defined<br> - Software install and set-up may be subject to “known issues”<br> - Challenges that readers might encounter are anticipated, and trouble-shooting steps are outlined |
| **Advanced** | - Significant prior knowledge and applied experience required<br> - Confident ability to infer `intermediate`-level steps expected<br> - Specialist or technical terms are used throughout, new concepts are explained<br> - Software and packages may be known for their complexity to install and set-up<br> - Challenges that readers might encounter are anticipated, and trouble-shooting steps are referenced |

