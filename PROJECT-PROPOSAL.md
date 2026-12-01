## 1. Project Overview

I propose to create a beginner-friendly guide to Docusaurus for technical writers who want to build their first documentation website. The guide will help readers create a basic project, add and organize content, preview changes, and build the site.
The documentation will be written in English and published in GitHub Wiki. The official documentation at [https://docusaurus.io/docs](https://docusaurus.io/docs) will be the primary technical source.

## 2. Target Audience

The target audience is technical writers using Docusaurus to create documentation sites. They are end-users of the tool, with basic computer and browser skills but no previous Docusaurus or web development experience.
Readers should be willing to use a text editor and follow explained terminal commands. No JavaScript or React knowledge will be assumed.

## 3. Scope

The tested Docusaurus version, operating system, and prerequisite software will be recorded before the procedures are finalized. All topics will use one consistent sample project.

## 4. Documentation Review and Quality

Before drafting, I will review the official pages listed in Section 5 and test the proposed workflow. The review will check whether beginners can identify prerequisites, understand commands and terminology, locate files, and verify results.
It will identify useful existing material, information that needs further explanation, and opportunities to separate concepts, procedures, and reference content.
I will use the 11-point quality framework from the group project for self-review: Helpful, Comprehensive, Searchable, Visual, Usable, Readable, Reliable, Grammatically Correct, Translatable, Accessible, and Appropriate Tone.

## 5. Proposed Topics

The Wiki will contain at least ten substantive topics, with one topic per Wiki page: two Concept, six Task, and two Reference topics.
A separate Home page will provide an introduction and navigation and will not count toward the ten-topic minimum.

| Section | Topic | Type | Main source page for review |
| --- | --- | --- | --- |
| Introduction | What Is Docusaurus? | Concept | Introduction |
| Introduction | Understanding the Docusaurus Project Structure | Concept | Installation |
| Getting Started | How to Create a Docusaurus Project | Task | Installation |
| Getting Started | How to Preview Your Site Locally | Task | Installation |
| Writing and Organizing Content | How to Add a Documentation Page | Task | Create a doc |
| Writing and Organizing Content | How to Add an Image to a Page | Task | Assets |
| Writing and Organizing Content | How to Organize the Documentation Sidebar | Task | Sidebar; Create a doc |
| Building the Site | How to Build Your Site | Task | Installation |
| Reference | Project Files and Folders | Reference | Installation |
| Reference | Basic Commands | Reference | Installation |

Concepts will explain relationships, tasks will guide actions, and references will summarize details. The grouped sidebar and related-topic links will support both sequential learning and quick lookup.
Titles may be refined after testing, while keeping the required topic count and distribution.

## 6. Templates, Writing, and Visuals

I will use the instructor’s Concept, Task, and Reference templates and check their current versions before drafting.
The writing approach will include:

- one main goal per Task topic;
- numbered steps and clear prerequisites;
- plain English and explanations of unfamiliar terms;
- clearly identified commands and file paths;
- consistent examples and expected results;
- tested code and configuration examples.

## 7. Swagger API Component

I will create a new API project in Swagger to document two endpoints for a fictional Documentation Catalogue API.

| Endpoint | Purpose |
| --- | --- |
| `GET /documents` | Return a list of document records. |
| `GET /documents/{documentId}` | Return one document record by its identifier. |

Each operation will include a summary, description, relevant parameters, response schemas and examples, and success and error responses.
The API will be identified as an educational example, not an official Docusaurus API. No working backend is planned.

## 8. GitHub Organization and Deliverables

The work will be managed in GitHub, and all documentation topics will be published as Wiki pages. The repository link will be added after project approval.

| Location | Planned deliverables |
| --- | --- |
| GitHub Wiki | Ten topics, Home page, and navigation |
| GitHub repository | Sample Docusaurus project, visual assets, and supporting material |
| Swagger | OpenAPI documentation for two endpoints |
