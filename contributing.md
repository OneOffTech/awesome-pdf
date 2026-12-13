# Contributing

Suggestions are welcome via an issue (Add entry form) or a pull request. Both are reviewed against the same criteria.

- [What we accept](#what-we-accept)
- [Requirements](#requirements)
- [Entry format](#entry-format)
- [Add an entry to the list](#add-an-entry-to-the-list)
- [Add a category](#add-a-category)
- [Review process](#review-process)
- [Curation](#curation)

## Etiquette

This project is open source, and as such, the maintainers give their free time to maintain the list and references held within. They make the list freely available in the hope that it will be of use to other developers and users. It would be extremely unfair for them to suffer abuse or anger for their hard work.

Please be considerate towards maintainers when raising issues or presenting pull requests. Let's show the
world that developers are civilized and selfless people.

It's the duty of the maintainer to ensure that all submissions to the project are of sufficient
quality to benefit the project. Respect the maintainer's decision, and do not be upset or abusive if your submission is not used.

## What we accept

Libraries, command line tools, APIs, specialised services and datasets for working with PDF, which do something distinctive or technically interesting.

Single-purpose tools are welcome too, for example a converter for a specific format or a utility for one print or archiving task. They are reviewed on how useful they are compared to what is already listed.

We do **not** accept:

- **Generic online PDF toolkits**, i.e. websites offering the usual set of merge, split, compress, convert, rotate or watermark utilities, unless they stand out: for example by being open source, working offline, or offering a capability that is not otherwise available in the list.
- **Products that are not mainly about PDF**, where PDF is only an export format.

Similar submissions, such as several HTML to PDF APIs, are reviewed together, so a decision may take longer while we compare them.

Submitting your own project is fine. Please tick the affiliation box in the form, it helps the review.

## Requirements

Every submission must meet all of the following:

- The link works and points directly to the project (no affiliate, tracking or redirect links).
- The entry is not already in the list and has no other open issue or pull request.
- **Hosted services and websites** publish a privacy policy and terms of service.
- **Libraries, command line tools and datasets** have a licence.
- The entry follows the [entry format](#entry-format) and passes [awesome-lint](https://github.com/sindresorhus/awesome-lint).

Beyond the requirements, we look at how the entry differs from what is already listed, project maturity (releases, documentation, activity), transparency (who builds it, pricing, verifiable privacy claims) and the quality of the description.

## Entry format

```markdown
- [Name](https://link) - Description of what it does.
```

- The description is a single, neutral sentence ending with a period.
- Describe what the project does, not how great it is: no "best", "free", "100%", exclamation marks or calls to action.
- Do not repeat the project name or "PDF tool" at the start of the description.
- Add new entries at the end of the relevant section.

## Add an entry to the list

1. Create a new issue using the **Add entry** form, or open a pull request editing `README.md`.
1. Use the name of the entry as the title.
1. Provide the link, type, category, licence or privacy policy and terms of service, and a description following the [entry format](#entry-format).

## Add a category

Curating a simple and accessible categorization is a challenge. Classification is subjective. Current categories:

- **Parsers, OCR and extraction**. Libraries and services that extract text, images or structured data from PDFs.
- **Creation and production**. Libraries or services that produce PDFs or transform existing PDFs.
- **Readers and viewers**. Applications or libraries that display PDFs in applications or on websites.
- **Validation and compliance**. Tools to verify conformance, accessibility (PDF/UA), archiving (PDF/A) and integrity.
- **Datasets**. PDF datasets to train vision-based AI/ML models or to test applications dealing with PDF processing.

Need a new category? [Open a discussion](https://github.com/OneOffTech/awesome-pdf/discussions/new/choose) providing the rationale of the category.

## Review process

A maintainer reviews each submission and labels it with one of:

- `triage:accepted` - the entry will be added (or the pull request merged).
- `triage:needs-changes` - something must be fixed; the comment lists what.
- `triage:needs-info` - more information is required.
- `triage:declined` - the submission does not meet the criteria; the comment says why.

Submissions waiting on changes or information are closed after 14 days without a response. You are welcome to submit again if the project changes meaningfully.

## Curation

Links and description may change over time. Feel free to submit a [pull request](https://github.com/OneOffTech/awesome-pdf/pulls) to make a correction.

To reduce duplication please check if an issue or pull request already exists for the change.
