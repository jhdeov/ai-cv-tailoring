# AI-assisted CV tailoring

**Document once. Optimize once per career field. Tailor repeatedly.**

This repository presents a workflow for using AI to create and tailor CVs efficiently. Instead of rewriting your CV from scratch for every job application, you build a comprehensive bank of professional experiences, filter it for a particular career field, and selectively tailor it to individual job descriptions.

This workflow grew out of my experience with structured authoring as a technical editor and my somewhat excessive use of LaTeX for publishing research in (computational) linguistics. The former taught me the principles of content reuse and version control, while the latter taught me how to optimize document layout and exercise precise control over formatting and length.

The workflow is particularly useful if you are applying to jobs across multiple career fields or have a diverse professional background. As a personal anecdote, I used this workflow to apply for over 1,000 jobs in four months while maintaining factual accuracy and tailoring my CVs to individual job descriptions, rather than submitting generic CVs or fabricating qualifications.

I developed this workflow using [Overleaf](https://www.overleaf.com/) as my LaTeX editor and ChatGPT as my AI assistant. You do not need to use LaTeX: you can use Microsoft Word, Google Docs, Markdown, DITA, or another authoring system. I chose LaTeX and Overleaf for precise length control, the ability to comment out reserve content, and version control through Overleaf's labeled version history. The workflow is not specific to Overleaf, LaTeX, or ChatGPT.

## Video demonstration

In this video, I demonstrate the workflow using my own CV in Overleaf and ChatGPT, showing how I create, tailor, and manage my LaTeX CVs in practice.

[Watch the tutorial demo](https://youtu.be/9oJBtzamH20)

## Workflow overview

| Stage | Output | Frequency | Estimated duration |
| --- | --- | --- | --- |
| 0. Prepare a base CV | Initial CV | Once | A few minutes if you have an existing CV |
| 1. Document your experience | Master-bank CV | Once, with occasional updates | A full day to several days |
| 2a. Create a master-field CV using Prompt 2 | Master-field CV | Once per field | A few hours |
| 2b. Measure available space | Additional bullet allowance | Once per master-field CV | A few minutes |
| 2c. Hide the reserve bank | Working master-field CV | Once per master-field CV | A few minutes |
| 2d. Save the master-field version | Labeled baseline | Once per master-field CV | A few minutes |
| 3. Tailor to a job posting | Job-specific CV | Every application | A few minutes |

These are estimates of your time and engagement, not AI processing time. Creating the master-bank CV may take several days as you gradually recall past experiences. Creating a master-field CV may require a few hours of reviewing and refining the output. Once these documents are established, the remaining steps should take only a few minutes each.

## Repository files

| Stage | LaTeX template or example | AI prompt |
| --- | --- | --- |
| 0 | [Blank template](latex/stage0_blanktemplate.tex), [Homer’s initial CV](latex/stage0_homer_basic.tex) | — |
| 1 | [Homer’s master-bank CV](latex/stage1_homer_bank.tex) | [Prompt 1: Master-bank CV](prompts/prompt1_masterbank.md) |
| 2 | [Homer’s master-field CV](latex/stage2_homer_field.tex) | [Prompt 2: Master-field CV](prompts/prompt2_masterfield.md) |
| 3 | Use your saved master-field CV | [Prompt 3: Job-specific tailoring](prompts/prompt3_tailorcv.md) |

## Stage 0: Prepare a base CV

Start with your existing CV or populate the [blank CV template](latex/stage0_blanktemplate.tex). Include your employment history, education, skills, and any professional experiences you have already documented.

You do not need to tailor this initial CV to a particular job or career field.

Example: [Homer Simpson’s initial CV](latex/stage0_homer_basic.tex).

## Stage 1: Create a master-bank CV

Provide your initial CV and [Prompt 1](prompts/prompt1_masterbank.md) to an AI assistant.

The AI will interview you about your professional experience, one position at a time. Answer its questions about your responsibilities, accomplishments, projects, collaborators, deliverables, tools, and skills. Quantify your experiences where possible.

Do not worry about relevance, page limits, or conciseness at this stage. The goal is to document everything potentially useful for future applications, including routine tasks that you might otherwise overlook.

At the end of the interview, the AI will consolidate your answers into a comprehensive master-bank CV. Save this document as your primary source of professional information. Update it as you gain new experiences.

Example: [Homer Simpson’s master-bank CV](latex/stage1_homer_bank.tex).

## Stage 2: Create a master-field CV

Repeat the following four steps for each career field you are targeting.

### Stage 2a: Generate the master-field CV using Prompt 2

Provide your master-bank CV and [Prompt 2](prompts/prompt2_masterfield.md) to the AI. Specify a target career field, such as technical writing, data analysis, or business administration.

The AI will filter out irrelevant information, merge related bullets, and optimize your headline, summary, skills, and experience for that field.

The resulting CV has two parts:

- **Page 1 — Core CV:** Approximately eight of your strongest, broadly relevant experience bullets, preferably occupying two lines each, along with your headline, summary, skills, and education.
- **Page 2 and subsequent pages — Reserve bullet bank:** Additional experiences that may be relevant to particular job postings within the field.

The first page should leave some room for additional experience bullets during job-specific tailoring. The reserve bank should contain relevant, consolidated bullets rather than every unused bullet from the master-bank CV.

Repeat this stage for each career field you are targeting. Keep the original master-bank CV unchanged.

Example: [Homer Simpson’s master-field CV](latex/stage2_homer_field.tex).

### Stage 2b: Determine available space

Compile or preview the master-field CV and inspect the first page.

1. Insert temporary dummy experience bullets, each occupying approximately two lines.
2. Add dummy bullets until you determine the maximum number that fits without overflowing the first page.
3. Record that number and remove the dummy bullets.

Use this number to populate the `[ADD NUMBER]` placeholder in [Prompt 3](prompts/prompt3_tailorcv.md). This gives the AI an explicit space constraint when recommending additional bullets.

### Stage 2c: Comment out the reserve bullet bank

If you are using LaTeX, comment out the reserve pages, including their page break and section headings. This allows you to compile only the core one-page CV while retaining the reserve bullets in the same source file.

When providing the master-field CV to the AI in Stage 3, include the complete source, including the commented-out reserve bank.

If your authoring software does not support commenting out content, you can maintain the reserve bank in a separate document instead.

### Stage 2d: Save the master-field version

Once you have finalized the master-field CV, measured the available space, and commented out the reserve bank, save a labeled version (e.g., `Master - Technical Writing`). This is your baseline for all applications within that field.

I use the version history and labeling functionality in Overleaf. If you use another authoring system, you can use its version history or maintain a separate, unchanged master file.

## Stage 3: Tailor to an individual job posting

Look for job postings that are relevant to your field. I personally recommend applying to jobs on [HiringCafe.com](hiringcafe.com) and using daily email alerts for new postings.

Provide the AI with the job description, your master-field CV (including the reserve bank), and [Prompt 3](prompts/prompt3_tailorcv.md). Specify the number of additional two-line bullets that can fit on the first page.

The AI will review the reserve bank and recommend changes using three main operations:

- **ADD:** Promote a relevant reserve bullet into the available space.
- **MERGE:** Incorporate relevant reserve evidence into an existing core bullet.
- **SWAP:** Replace an existing core bullet with a more relevant reserve bullet.

The AI may also recommend changes to your headline, summary, and skills while maintaining their approximate length. It will explain the rationale and priority of its proposed changes.

For each application:

1. Start from the saved master-field version.
2. Review the AI recommendations and apply the changes you agree with.
3. Compile or preview the tailored CV. Verify that it fits on one page and does not include the reserve bank.
4. Download and submit the tailored CV.
5. Revert the source document to the saved master-field version.

Always start the next application from the unchanged master-field version rather than a previously tailored CV. This prevents job-specific changes from accumulating across unrelated applications. If you work with separate copies instead of version history, simply return to the unchanged master file.

## Do I need to use LaTeX?

No. Although I developed this workflow using LaTeX, the underlying methodology is format-independent.

I personally use LaTeX with Overleaf for three main reasons:

- **Length control:** I can control the formatting and page layout, and determine how much space is available for additional experience bullets.
- **Commenting:** I can retain an entire reserve bullet bank within the same source file without including it in the compiled PDF.
- **Version control:** Overleaf lets me label the master-field version and revert to it after each application.

You can use Microsoft Word, Google Docs, Markdown, DITA, or any other authoring system you prefer. Adapt the prompts to request output in your preferred format, and maintain the reserve bank separately if necessary.

The important part is the separation between the master-bank CV, master-field CV, and job-specific CV, not the choice of authoring software.

## Worked example: Homer Simpson

The worked example uses Homer Simpson as a fictional job applicant with experience as a nuclear safety inspector, snow removal business owner, and bowling alley attendant.

The example demonstrates how to document a diverse employment history and then repurpose relevant experiences for a career in technical writing. For example, equipment operating instructions, safety checklists, employee training, and technical reports can all provide evidence of transferable technical communication skills.

The example uses simulated interview answers, dates, accomplishments, and metrics for demonstration purposes. These are not intended as canonical facts about the character.

## Best practices

- Verify all AI-generated content against your actual experience. Never invent qualifications, responsibilities, accomplishments, or metrics.
- Preserve relevant details and quantitative evidence. Prefer information-dense bullets over unnecessarily short bullets.
- Do not add irrelevant experience merely to match keywords or fill available space.
- Review the actual rendered CV: the AI cannot reliably determine line wrapping or page length from source text alone.
- Avoid sharing confidential employer information or unnecessary personal information with AI tools.
- Preserve your master-bank CV and saved master-field versions. Revert to the appropriate master-field baseline after each application.

The AI assists with information gathering, filtering, and editing. You remain responsible for the accuracy and final presentation of your CV.
