# OPC E-commerce Skills

This repository stores reusable skills for e-commerce operations, product research, listing creation, and marketplace workflow support.

## Available Skills

### Amazon Listing v2

Path: `skills/amazon-listing-v2/SKILL.md`

`amazon-listing-v2` is a structured Amazon listing creation skill. It helps generate or optimize Amazon listings by combining product facts, competitor insights, keyword strategy, customer language, Rufus/COSMO semantic coverage, A9 keyword placement, and compliance review.

Use this skill when working on:

- Amazon listing writing or optimization
- Title and bullet point creation
- Product description and search terms
- Product fact validation
- Competitor parity and gap analysis
- Keyword layout and SEO structure
- Rufus/COSMO semantic mapping
- QA answer banks and compliance audits

## Repository Structure

```text
skills/
  amazon-listing-v2/
    SKILL.md
```

Each skill should live in its own folder under `skills/` and include a `SKILL.md` file with front matter metadata and workflow instructions.

## Usage

Copy or install the desired skill folder into a Codex skills directory, or reference the skill content directly when building e-commerce workflows.

For Codex-compatible skills, keep the folder structure intact:

```text
<skills-root>/amazon-listing-v2/SKILL.md
```

## Maintenance Notes

- Keep skill instructions specific, operational, and easy to follow.
- Avoid mixing unrelated workflows into one skill.
- Update the README when new skills are added.
- Preserve compliance, fact-checking, and source-of-truth rules for marketplace content workflows.
