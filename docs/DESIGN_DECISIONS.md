# Design decisions

<!-- VENDORED HEADER: START -->
Record each durable decision about how this code and repository are shaped, once it is settled, with
the reasoning a later reader needs. Guidance Neil Voss states belongs in
[HUMAN_GUIDANCE.md](HUMAN_GUIDANCE.md), dated history in `docs/CHANGELOG.md`, open discussion in
`docs/active_plans/decisions/`. [PROPAGATED HEADER - ENTRIES BELOW ARE YOURS]
<!-- VENDORED HEADER: END -->

Write each decision as a level-three heading with these four fields. `Owner` names the
authoritative code or contract document, rather than a person.

```markdown
### <decision title>

**Decision.** <the durable direction>

**Why.** <the reason it was chosen>

**Consequence.** <the constraint a future change preserves>

**Owner.** <the authoritative code or contract doc>
```

## Catalog maintenance

### Keep proposal copies aligned

**Decision.** Edit the Council ODT and export the clean PDF from it. Mirror changes
to Requirements and both degree maps in [the HTML fragment](../catalog/ms_requirements.html).

**Why.** The fragment supports manual web entry and covers only part of the proposal.
The [published entry](https://catalog.roosevelt.edu/graduate/health-science/bioinformatics-computational-biology-ms/)
is the comparison baseline. Its degree maps can lag behind its requirements.

**Consequence.** Compare the published HTML with the proposal for the inline redline.
Check each tab, including both maps. Verify that accepting the changes reproduces the
proposal and inspect page breaks in both PDFs. Check internship codes against the
[graduate Biology catalog](https://catalog.roosevelt.edu/graduate/courses/biol/).
BIOL 496 is Biology Internship. The older BIOL 491 reference is Medical Shadowing.

**Owner.** [Council proposal](../catalog/graduate_council_catalog_entry.odt).

### Check both degree maps

**Decision.** Count each graduate course once toward the degree. A core course
also satisfies its field minimum. Additional core options can fill elective slots.

**Why.** The proposal requires 30 graduate credits. A map showing 36 includes
6 undergraduate bridge credits outside the degree. The 12 natural science and
9 computing credits are minimums across the 27 core and elective credits.

**Consequence.** Verify 9 core, 18 elective and 3 capstone or approved internship
credits in each map. Check prerequisites, linked labs and actual section locations
before recommending a sequence. Historical offerings do not guarantee future access.

**Owner.** [Proposed requirements and maps](../catalog/ms_requirements.html).
See [bridge sections](../advising/BRIDGE_AVAILABILITY.md) and
[graduate sections](../advising/GRADUATE_AVAILABILITY.md) for scheduling evidence.
