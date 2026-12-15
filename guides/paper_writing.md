# 📝 Doing Systems Research and Writing a Paper

This guide collects the practices we use in DSR Lab for doing systems research and turning it into a paper for a peer-reviewed journal or conference. It covers the whole path: finding good papers, getting an idea, structuring the manuscript, writing clear sentences, presenting results, and using tools along the way.

> **Note:** This is not a research methodology course. It is a practical guide based on what we repeatedly discuss in supervision sessions.

## 📑 Table of Contents

1. [Research and Writing Are Two Different Skills](#1-research-and-writing-are-two-different-skills)
2. [Reading: You Are What You Read](#2-reading-you-are-what-you-read)
3. [Choosing Where to Publish](#3-choosing-where-to-publish)
4. [Managing References](#4-managing-references)
5. [Getting a Research Idea](#5-getting-a-research-idea)
6. [Structuring the Paper](#6-structuring-the-paper)
7. [Writing the Abstract](#7-writing-the-abstract)
8. [Writing the Introduction](#8-writing-the-introduction)
9. [Writing Related Work](#9-writing-related-work)
10. [Writing the Core Sections](#10-writing-the-core-sections)
11. [Evaluation and Reporting Findings](#11-evaluation-and-reporting-findings)
12. [Figures, Diagrams, and Captions](#12-figures-diagrams-and-captions)
13. [Writing Clear Sentences](#13-writing-clear-sentences)
14. [Pre-Submission Checklist](#15-pre-submission-checklist)
15. [Further Reading](#16-further-reading)

---

## 1. Research and Writing Are Two Different Skills

Doing good research does not automatically produce a good paper. Treat them as two separate skills and practice both.

- **Research** is finding a problem, designing a solution, and running experiments.
- **Writing** is convincing a reviewer, in a few pages (less is better), that the problem matters and that your solution works.

> 💡 **Two years of experiments may end up as two sentences in the paper.** Reviewers judge what is on the page, not how much effort went into it. Report what supports your claims, and cut the rest.

## 2. Reading: You Are What You Read

The quality of your ideas follows the quality of what you read. Spend time filtering before you spend time reading.

### Judging a paper's quality

Use this rule of thumb, in order:

1. **Venue:** Where was it published? (See the ranking sources below.)
2. **Authors:** Are they established in this area? Check their other publications and affiliations.
3. **Content:** Is the problem clear, the method sound, and the evaluation convincing?

### Ranking sources


| Source                                                                            | What it tells you                                                                 |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [CORE Rankings](https://portal.core.edu.au/conf-ranks/)                           | Rank of computer science conferences (A\*, A, B, C).                              |
| [CCF Ranking](https://www.ccf.org.cn/en/) (China Computer Federation)             | Rank of CS conferences and journals (A, B, C).                                    |
| [Google Scholar Metrics](https://scholar.google.com/citations?view_op=top_venues) | h5-index of venues by field.                                                      |
| [SCImago Journal Rank](https://www.scimagojr.com/)                                | Journal quartile (Q1–Q4) by subject area.                                         |
| Conference edition number                                                         | A conference in its 30th edition is usually more established than one in its 2nd. |


### Finding more papers from one good paper

Once you have a good paper, use it to find others:

- **Backward looking:** read the papers in its reference list (older work it builds on).
- **Forward looking:** use the "Cited by" link on [Google Scholar](https://scholar.google.com/) to find newer papers that build on it.
- **AI-based tools:** You may want to use [https://www.alphaxiv.org/](https://www.alphaxiv.org/), [https://consensus.app/](https://consensus.app/), [https://www.litmaps.com/](https://www.litmaps.com/) to help find relevant literature.

## 3. Choosing Where to Publish

### Types of venues for Computer Science and/or Information Technology


| Type                             | Characteristics                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Conference paper**             | Fast review cycle, fixed deadlines, presented in person. The main venue type in computer science. |
| **Journal article**              | Longer, more complete work. Review takes longer and often has several revision rounds.            |
| **Special issue** (of a journal) | Themed collection with its own deadline. Usually faster than a regular journal submission.        |
| **Letter**                       | Short journal paper for a focused, timely result.                                                 |
| **Magazine**                     | Accessible articles for a broader audience, often less technical.                                 |
| **Technical report**             | Not peer-reviewed. Useful for documenting details or making work available early.                 |


### Things to know

- **Journals are slow** compared with the fast pace of computer science. Expect months for review and revision. Special issues are usually faster.
- **Some venues charge fees.** Check the article processing charge (APC) for open access journals and the registration fee for conferences before submitting.
- **Conference first, then journal** is a common pattern in CS: publish the core idea at a conference, then submit an extended version to a journal. Check the journal's policy on extended conference papers.
- **Some conferences work like journals:** long page limits, multiple submission deadlines per year, and a rebuttal phase where you respond to reviewers.
- **Graduation requirements:** check the publication requirements of your study program before choosing a venue.

### Target venues

Here at DSR Lab, we maintain a list of reputable conferences (and some journals) that matches with our research interest: [http://ugm.id/dsrlabcfp](http://ugm.id/dsrlabcfp). We prefer quality over quantity! Aim for the best!

## 4. Managing References

Use a reference manager from the start. We recommend [**Zotero**](https://www.zotero.org/).

- **Folders (collections):** create one collection per project or paper, with sub-collections by topic (for example, `Baselines`, `Datasets`, `Background`).
- **Tags (labels):** tag papers by status (`to-read`, `read`, `key-paper`) and by attribute (`survey`, `uses-dataset-X`).
- **Notes:** write a few lines in your own words after reading each paper. These notes become your literature review later.
- **Citations:** use the Zotero plugin for Word, or export a `.bib` file for LaTeX. Never type references by hand.

## 5. Getting a Research Idea

### Know the two types of papers

- **Survey papers** summarize and organize a field. Read these first when entering a new area: they give you the vocabulary, the main approaches, and the open problems.
- **Technical papers** propose a new method, system, or result. These are where you find specific gaps to build on.

### Build on top of something

Good ideas rarely come from nothing. They usually come from combining or extending existing work:

1. **Collect keywords** from survey papers and key technical papers in your area.
2. **Build a literature review table** (see below) of recent technical papers.
3. **Look for small room for improvement:** a limitation the authors admit, a missing comparison, an unrealistic assumption, or a metric nobody measured.
4. **Combine ideas** from multiple papers: a technique from paper A applied to the problem in paper B.
5. **Find an appropriate use case** that makes the problem concrete and the evaluation realistic.

### Literature review table

Keep a spreadsheet with one row per paper. Suggested columns:


| Column                       | Example content                                                 |
| ---------------------------- | --------------------------------------------------------------- |
| Reference                    | Author, year, title                                             |
| Venue and rank               | Conference or journal, CORE/SCImago rank                        |
| Problem                      | What problem the paper solves                                   |
| Approach                     | Method, system, or algorithm proposed                           |
| Use case / dataset / testbed | Where and how it was evaluated                                  |
| Metrics                      | What was measured                                               |
| Key results                  | Main numbers or findings                                        |
| Limitations                  | What it does not handle, or its assumptions                     |
| Relevance to our work        | How it relates to your idea (baseline, inspiration, competitor) |


The **Limitations** column is where your research gap usually appears.

> 💡 For more ways to identify research gaps, see the [post on research gaps by Emmanuel Tsekleves](https://www.linkedin.com/posts/emmanueltsekleves_researchgaps-phdtopic-activity-7437853666902163457-LD4H).

## 6. Structuring the Paper

Many fields use the **IMRaD** structure (Introduction, Methods, Results, and Discussion). Systems research papers usually follow a variation of it:

1. **Introduction**
2. **Related Work**
3. **Core sections** with descriptive names, for example *System Design*, *Proposed Clustering Method*, *Implementation*
4. **Evaluation** (Results and Discussion)
5. **Conclusion**

Some notes on structure:

- **The introduction is the most important section.** Many reviewers decide on their impression of the paper after reading it.
- **Results and discussion can be in the same section**, in separate subsections: first report what you observed, then explain why it happened and what it means.
- **Name core sections after their content**, not generically. "Adaptive Scheduler Design" tells the reader more than "Proposed Method".
- **Use the venue's template** from the start, so you always know how much space you have.

## 7. Writing the Abstract

An abstract is a short version of the whole paper. Use this structure:


| Part                  | Length        | Content                                                                                                     |
| --------------------- | ------------- | ----------------------------------------------------------------------------------------------------------- |
| **Problem**           | 1–2 sentences | What problem exists and why it matters.                                                                     |
| **Recent efforts**    | 1 sentence    | What has been tried and what is still lacking. Often starts with *"However, ..."* or *"Nevertheless, ..."*. |
| **Proposal / method** | 2–3 sentences | What you propose and how it works.                                                                          |
| **Results**           | 2–3 sentences | Main results, with numbers where possible (for example, *"reduces latency by 35%"*).                        |


Write the abstract last, after the rest of the paper is stable.

## 8. Writing the Introduction

The introduction follows the same logic as the abstract, with more space:


| Part                  | Length            | Content                                                                                                                        |
| --------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Background**        | 1 paragraph       | General context of the problem.                                                                                                |
| **Research problem**  | 1–2 paragraphs    | The specific technical problem. Compare with previous studies: what the state of the art (SOTA) does and where it falls short. |
| **Proposed solution** | 2–3 paragraphs    | Your approach, why it addresses the gap, and your expected or obtained results. End with a clear list of **contributions**.    |
| **Paper structure**   | 1 short paragraph | *"The rest of this paper is organized as follows. Section 2 ..."*                                                              |


A reviewer should be able to answer these questions after reading only the introduction: *What is the problem? Why is the current SOTA not enough? What do you propose? What did you achieve?*

## 9. Writing Related Work

- **Group papers by theme or approach**, not by listing one paper per paragraph. For each group, summarize what they do and what they share as a limitation.
- **End each group with how your work differs.** Related work is an argument for your gap, not a reading list.
- **Use a comparison table** when there are many closely related papers. Your literature review table from [Section 5](#5-getting-a-research-idea) is a good starting point.

### Word usage


| ❌ Avoid        | ✅ Use instead                | Why                                                                             |
| -------------- | ---------------------------- | ------------------------------------------------------------------------------- |
| Related Works  | Related Work                 | *Work* in this sense is uncountable. *Works* means artistic works or a factory. |
| researches     | studies, research            | *Research* is uncountable.                                                      |
| previous works | previous studies, prior work | Same reason as above.                                                           |


Example phrases: *"... in several previous studies of relevant work"* or *"... as shown in many previous studies"*.

## 10. Writing the Core Sections

The core sections describe your design, method, or system. Make them easy to follow:

- **Start with an overview diagram** of the whole system or method, then explain each component.
- **Define the problem formally** when it helps, using clear mathematical notation.
- **Mathematical notation:**
  - Define every symbol the first time it appears.
  - Keep notation consistent across the paper (the same symbol always means the same thing).
  - For papers with many symbols, add a notation table.
- **Explain design decisions:** why this approach and not an obvious alternative.

## 11. Evaluation and Reporting Findings

### Designing the evaluation

- **State what you want to show** before running experiments. Each experiment should answer one question that supports a claim in the introduction.
- **Compare against baselines:** the SOTA methods from your related work, not only a naive approach.
- **Describe the setup** so others can reproduce it: hardware, software versions, datasets, parameters, and number of runs.

### Common metrics in systems research


| Category                     | Examples                                                      |
| ---------------------------- | ------------------------------------------------------------- |
| Performance                  | Latency, throughput, response time, completion time           |
| Scalability                  | Performance as the number of nodes, users, or data size grows |
| Resource usage               | CPU, memory, network bandwidth, storage, energy consumption   |
| Overhead                     | Extra cost of your method compared with a baseline            |
| Reliability                  | Availability, failure rate, recovery time                     |
| Accuracy (for ML-based work) | Accuracy, precision, recall, F1-score                         |


Choose metrics that match your claims. If you claim your system is efficient, measure resource usage, not only accuracy.

### Reporting findings

- **Lead with the takeaway**, then show the evidence. *"Our method reduces latency by 35% compared with X (Fig. 5)"* is better than *"Fig. 5 shows the latency results."*
- **Report variation** (standard deviation or confidence intervals) when results come from multiple runs.
- **Explain unexpected results** in the discussion instead of hiding them.

## 12. Figures, Diagrams, and Captions

### Tools

- **Diagrams:** [draw.io](https://www.drawio.com/), [Inkscape](https://inkscape.org/), or TikZ (LaTeX), or use an AI-based tool such as [PaperBanana](https://github.com/dwzhu-pku/PaperBanana). As an alternative, see our [AI Figure Drawing Guide](ai_figure_drawing.md), where an AI agent draws the diagram in Figma using our `academic-figure-drawing` skill.
- **Plots:** Python (matplotlib, seaborn) or similar. For combining Python plots with Inkscape, see [inkscape_python_figures](https://github.com/otvam/inkscape_python_figures).

### Layout in double-column papers

- **Single-column figures** fit within one column and are the default.
- **Double-column figures** span the full page width (in LaTeX, `figure*`). Use them for overview diagrams or wide plots.
- **Prefer horizontal layouts** for diagrams, so they use the column width without taking too much vertical space.
- **Match font sizes** in figures to the paper's text size. Text in a figure should never be much smaller than the caption.

### Quality

- **Use vector formats** (PDF, SVG, EPS) for diagrams and plots, so they stay sharp when zoomed. Use high-resolution images only for photos or screenshots.
- **Make plots readable in grayscale:** use different line styles or markers in addition to color.
- **Cite the source** of any figure taken or adapted from another paper.

### Captions

- **Make captions self-contained:** a reader should understand the figure from the caption alone.
- **State the takeaway**, not only what is plotted. *"Latency under increasing load. Our method stays below 100 ms up to 1,000 users."*

## 13. Writing Clear Sentences

Unlike novels or stories, academic writing should be **unambiguous, clear, and simple**.

- **Prefer active voice.** Aim for roughly 80% active and 20% passive.
  
  | Passive                                  | Active                            |
  | ---------------------------------------- | --------------------------------- |
  | The data was processed by the scheduler. | The scheduler processes the data. |
  
- **Put the important information at the end of the sentence.** Readers naturally emphasize the second half of a sentence, so start with familiar information and end with the new point.
  
  | Weaker                                             | Stronger                           |
  | -------------------------------------------------- | ---------------------------------- |
  | A 35% latency reduction is achieved by our method. | Our method reduces latency by 35%. |
  
- **Avoid nominalization** (turning verbs into nouns). It makes sentences longer and vaguer.
  
  | Nominalized                                      | Direct                           |
  | ------------------------------------------------ | -------------------------------- |
  | We perform an analysis of the results.           | We analyze the results.          |
  | The implementation of the system was done in Go. | We implemented the system in Go. |
  
- **Paraphrase, do not copy.** Rewrite ideas from other papers in your own words and cite them. Copying sentences, even with a citation, can be flagged as plagiarism.
- **Use the [Academic Phrasebank](https://www.phrasebank.manchester.ac.uk/)** (University of Manchester) for common phrases in each part of a paper.

## 15. Pre-Submission Checklist

- [ ] The venue's rank and fees have been checked.
- [ ] The paper uses the venue's template and fits the page limit.
- [ ] The abstract covers problem, recent efforts, proposal, and results.
- [ ] The introduction states the problem, the SOTA gap, the proposal, and a list of contributions.
- [ ] Related work is grouped by theme and explains how this work differs.
- [ ] Every claim in the introduction is supported by an experiment in the evaluation.
- [ ] Baselines include relevant SOTA methods.
- [ ] Every symbol is defined and notation is consistent.
- [ ] Figures are vector format, readable at print size, and have self-contained captions.
- [ ] Figures from other sources are cited.
- [ ] Sentences are mostly active voice and free of nominalization.
- [ ] No "Related Works", "researches", or "previous works".
- [ ] All references were managed in Zotero and have been checked.
- [ ] AI use follows the venue's policy.

## 16. Further Reading

- [Academic Phrasebank](https://www.phrasebank.manchester.ac.uk/), University of Manchester
- [inkscape_python_figures](https://github.com/otvam/inkscape_python_figures), for publication-quality figures with Python and Inkscape
- [Post on research gaps](https://www.linkedin.com/posts/emmanueltsekleves_researchgaps-phdtopic-activity-7437853666902163457-LD4H), by Emmanuel Tsekleves
- [Thesis Writing Guide](thesis_writing.md) (in Bahasa Indonesia), for bachelor and master theses

---

*This guide is updated regularly. Suggestions are welcome: talk to your supervisor or a DSR Lab member.*