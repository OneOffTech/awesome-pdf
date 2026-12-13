# Reply templates

Rules for every reply:

- Short, neutral, in English. One greeting line at most.
- Name the failed requirement or the weak criterion in plain words. Never mention scores or the rubric.
- Link the relevant `contributing.md` section. Base URL: `https://github.com/OneOffTech/awesome-pdf/blob/main/contributing.md`
- Declines are final: no invitation to debate. Needs-changes lists exactly what to change.
- Fill `{placeholders}`; delete optional lines in `[brackets]` that don't apply.

## accepted

```
Thanks for the suggestion. {Name} will be added to **{Category}** as:

- [{Name}]({url}) - {description}

[The description was shortened to match the [entry format]({base}#entry-format).]
[It fits better under {Category} than {submitted category}.]
```

For an accepted PR:

```
Thanks, merging. [I adjusted the description to match the [entry format]({base}#entry-format).]
```

## needs-changes

```
Thanks for the suggestion. Before it can be added, please:

- {specific change 1}
- {specific change 2}

See the [entry format]({base}#entry-format) and [requirements]({base}#requirements). This will be closed if there is no update within 14 days.
```

## needs-info

```
Thanks for the suggestion. Could you provide:

- {missing item, e.g. "a link to the privacy policy and terms of service" or "the licence of the repository"}

See the [requirements]({base}#requirements). This will be closed if there is no update within 14 days.
```

## could-not-check

Use with `needs-info` when the link responds but the product can't be loaded or tried.

```
Thanks for the suggestion. I wasn't able to review it: {what happened, e.g. "the site responds, but the tools did not load in the browser" or "trying it requires an account"}.

Could you check that it works, or share how to try it (for example a demo or sample output)? This will be closed if there is no update within 14 days.
```

## declined

Pick one reason line.

```
Thanks for the suggestion. It won't be added to the list.

{reason}

See [what we accept]({base}#what-we-accept).
```

Reason lines:

- **Generic toolkit:** `The list doesn't include generic online PDF toolkits (merge, split, compress, convert and similar utilities).`
- **Off-topic:** `The list focuses on tools whose main purpose is working with PDF; {Name} is primarily {what it is}.`
- **Already listed:** `{Name} is already in the list.` (link to the line)
- **Legal missing after follow-up:** `Hosted services need a published privacy policy and terms of service.` / `Libraries and datasets need a licence.`
- **Below the bar:** `At the moment it overlaps with entries already in the list and doesn't add a capability that's missing.` (use for low distinctiveness/maturity; don't list every weak point)

## duplicate

```
Thanks. This is already proposed in #{number}, so I'm closing this one in favour of it.
```

## stale

```
Closing as there has been no update for 14 days. Feel free to open a new submission once the points above are addressed.
```

## backlog

Used once, for backlog submissions the rubric declines.

```
Thanks for the suggestion, and sorry for the slow response.

We have published [clearer criteria]({base}#what-we-accept) for what the list includes, and this submission doesn't fit them, so I'm closing it. If the project changes meaningfully, you are welcome to submit it again.
```
