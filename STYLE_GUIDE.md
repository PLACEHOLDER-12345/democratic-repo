# Style Guide for Law

by Guardian & Repository Founder \[PLACEHOLDER\]

# Foreword
## Preamble & Purpose
The purpose of this document shall be to establish a readable, simple system of which laws can be drafted, proposed, and passed in the Democratic Repo. This document shall serve as a guide for all members of the Democratic Repo to understand how to draft law.

## Table of Contents

§1. General Guidelines -
§2. Hierarchy of an Act -
§3. Lists -
§4. Special Parts of an Act (e.g. Preamble, Definitions, etc.)

## §1. General Guidelines

1. **Medium of Writing** - All laws shall be drafted either on Google Docs or Markdown. Google Docs is preferred for collaborative drafting, while Markdown is preferred for final versions of law. This guide shall assume Markdown use and guidelines shall be written with Markdown in mind.
2. **Fonts on GDocs** - If ever drafting on Google Docs, the font used shall be legible and simple, and should be from 8-16 pt. Some examples are:

    a. Arial,

    b. Calibri,

    c. Times New Roman, etc.

3. **Indents & Alignment on GDocs** - If ever drafting on Google Docs, the text shall be aligned to the left, and indents shall be anywhere from .5 to 1.0 inches.
4. **Authorship** - You must include your name in the Act as a sign of authorship. If you are drafting a law with multiple authors, you must include all authors' names in the Act.
5. **Language** - All laws must be written in English. If you are drafting a law in another language (though you shouldn't), you must provide an English translation of the law.
6. **Minor Rulebreaks** - Minor rulebreaks in this guide are allowed, but should be avoided. If you are unsure about a rule, you may ask the Guardian for clarification. The Guardian shall correct these rulebreaks when pull-requesting the law to main/master.
7. **Examples** - Let it be known that this entire Guide is an example, following the provisions set herein.

## §2. Hierarchy

**THE TITLE**

1.  a. **Title** - The Title of an Act shall have Heading 1 (#) formatting. The Title of an Act should be short and match the purpose of the Act. The Title should not have profanity or other examples of bad language. The Title should be readable.

    b. **Abbreviations** - The Title may be abbreviated or acronymized; abbreviations/acronyms must be included near the Title of the Act. Abbreviations/acronyms must be readable and understandable.

**SUPER-SECTION & SECTION STRUCTURE**

2.  a. **Sections** - The basic divisions of an Act shall be Sections, each containing Paragraphs of law. Sections shall be numbered with Arabic numerals (1, 2, 3, etc.), and use Heading 2 (##) along with the § symbol before the number. Sections shall be titled with a short, readable title that summarizes the Section's purpose.

    b. **One-Section Acts** - If an Act has only one Section (for example: tiny amendments), the Section may be omitted, and the Paragraphs of law may be placed directly under the Title of the Act.

3.  **Articles** - For very long Acts, Sections may be grouped into Articles. Articles shall be numbered with Roman numerals (I, II, III, etc.), and use Heading 1 (#) along with the text "Article", before the number. Articles shall be titled with a short, readable title that summarizes the Article's purpose. 

4.  **Higher** - If Articles aren't enough, the drafter may utilize their own scheme of higher divisions.

**SUB-SECTION STRUCTURE**

5. **Divisions** - For very long Sections, Paragraphs may be grouped into Divisions. Divisions shall have **optional numbering** (preferably none), and shall be written in **ALL-CAPS and bold text**. Divisions shall be titled with a short, readable title that summarizes the Division's purpose.

6. **Paragraphs** - The basic units of law shall be Paragraphs. Paragraphs shall be numbered with Arabic numerals (1, 2, 3, etc.), and use normal text. You may have bold text for a blurb explaining the Paragraph's purpose, but this is optional. 

    a. **One-Paragraph Sections** - If a Section has only one Paragraph, the Paragraph number may be omitted, and the text of the law may be placed directly under the Section title.

    b. **Prohibition on Paragraph Numbering Resets** - Paragraph numbers shall not reset at the start of a new Division.

    c. **Closely-related Paragraphs** - If two or more Paragraphs are closely related, they may be grouped into a single Paragraph with subparagraphs. See ¶7 of this section as an example.

7.  a. **Sub-Paragraphs** - Clarifications, clauses, and other subsections of Paragraphs shall have one indent after the main paragraph, and be numbered a, b, c, ...

    b. **Deeper** - This system can extend forever for things like clauses of clauses. Second-level subparagraphs shall be numbered i, ii, iii, ... and have two indents. Third-level subparagraphs shall be numbered A, B, C, ... and have three indents. Observe the following table for deeper. Four levels is the recommended maximum.

|Level|Numbering|
|---|---|
|0 (paragraph)|1, 2, 3|
|1 (subparagraph)|a, b, c|
|2 (sub-subparagraph)|i, ii, iii|
|3|A, B, C|
|4|I, II, III|
|5|Further level numbering is up to the drafter's discretion.|

## §3. Lists
Lists can be ordered or unordered. Ordered lists shall be numbered just like a subsection of the introductory provision, for example: (a, b, c if introductory provision is 1). Make sure to indent them properly. Mixing ordered & unordered lists is fine but should be avoided.

## §4. Special Parts of an Act

**PREAMBLES**

1.  **Generally** - It is recommended for Acts to have a Preamble before the Act, as to explain to the Senate and future readers of the law why this Act should pass, and/or background on the Act.
2.  **Formatting** - Every point in the preamble must start with **WHEREAS**, **CONSIDERING**, or any other introductory clause starter.

**DEFINITIONS**

3.  a. **Generally** - When using vague terms in an Act, there should be a Definitions article before the Act. This Definitions list shall be formatted just like an ordinary section, with each item being a paragraph. 

    b. **Example** - An example of a Definition list is as follows:

    ```md
    ## Definitions

    In this Act, the following terms shall have the following meanings:

    1. **Term 1** - Definition.
    2. **Term 2** - Definition.
    ```

**AMENDMENTS, REPEALS, & ADDITIONS**

4. **Amendments** - Amendments to existing law must include -
    
    a.  i. The law that is being amended,

        ii. The provisions of the law that are being amended, 

        iii. An optional disambiguation marker whenever there's multiple instances of the same provision in the provision being amended,

    b.  The old passage of law that is being amended (as to show what the law was like before), and

    c.  The new passage of law that is being amended (as to show what the law will be like after the amendment).

    d.  **Example:**

    ```md
    4. **Reducing the Harassment Sentence** - §302-¶2 of the Penal Code shall be amended by replacing "3 months banned" with "2 months banned".
    ```

5. **Repeals** - Repeals of existing law must include -

    a.  The law that is being repealed,

    b.  The provisions of the law that are being repealed, 

    c.  An optional disambiguation marker whenever there's multiple instances of the same provision in the provision being repealed.

    d.  **Example:**

    ```md
    7. **Repealing the Harassment Sentence** - §302-¶2 of the Penal Code shall be repealed.
    ```

6. **Additions** - Additions to existing law must include -

    a.  The law that is being added to,

    b.  The provisions of the law that are being added to, 

    c.  An optional disambiguation marker whenever there's multiple instances of the same provision in the provision being added to.

    d.  **Example:**

    ```md
    9. **Adding a Harassment Sentence** - §302 of the Penal Code shall be amended by adding a new ¶3, which reads as follows: "¶3. Constructive criticism is exempt from this section unless the victim finds major offense."
    ```