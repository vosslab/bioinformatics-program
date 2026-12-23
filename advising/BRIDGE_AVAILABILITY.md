# Bioinformatics bridge course availability

A biology graduate based in Schaumburg could not complete the proposed two-course
computational bridge on that campus in any of the eight terms reviewed. No term offered
two distinct computational options online either. Bioinformatics has secured access to
CST 354. CST 333 Database Systems is excluded from the bridge.

## Combining bridge and graduate courses

During the first year, pair online CST 354 with a graduate course
that meets in Schaumburg. In Spring 2027, BIOL 450-24 Cancer Biology is the strongest
recurring option for a student with BIOL 301 or equivalent preparation. Only the
graduate course counts toward the degree. See [GRADUATE_AVAILABILITY.md](GRADUATE_AVAILABILITY.md)
for meeting times and alternatives.

## Other Schaumburg courses reviewed

An all-subject Course Finder search with campus code 2 across the same eight terms
identified these courses outside the computational bridge.

| Course | Schaumburg evidence | Fit for biology graduates |
| --- | --- | --- |
| DSIT 103 Introduction to Data Analytics | Fall 2025 and 2026, face to face | Focuses on spreadsheet formulas, charts and reports. |
| INFS 330 Management Information Systems | Spring 2027, Monday evenings | Surveys business systems, including databases. The description does not specify SQL practice. |
| BIOL 318 Biostatistics | Fall 2026, hybrid and videoconferenced | Cross-listed with BIOL 418, already a graduate elective. Students could take the graduate course alongside the bridge if eligible. |

## Spring 2027 advising

- **CST 354 Introduction to Programming** has two online listings, sections 98 and BR
  (CRNs 23774 and 24835). They are cross-listed with one another. The published notes
  still name only CST and CSIA bridge students. The program confirms Bioinformatics access.
- **CST 280 Introduction to Algorithms** meets in Chicago on Tuesdays and Thursdays from
  1:30 to 2:45 p.m. (CRN 22303). CST 354 with a C- or better is one way to meet its
  prerequisite. Plan for programming first when students lack equivalent preparation.
- **MATH 246 Linear Algebra** has two Chicago sections and requires prior math coursework.
  **MATH 245 Discrete Structures** has no spring listing.

To retain the current course list and give students an in-person option, request
a recurring Schaumburg CST 280 after CST 354. Spring and Summer 2026 show an
online sequence as a fallback. Summer 2026 was the only online CST 280 listing
(CRN 32208). Summer 2027 falls outside this review.

## Sections by term

Counts are distinct section listings. C means Chicago, S Schaumburg and O online.
A dash means no matching listing. Cross-listed sections can share a class.

| Term | CST 354 | CST 280 | MATH 245 | MATH 246 | BIOL 202 | BIOL 301 | CHEM 201 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fall 2024 | 2O | 2C | 1C | - | 1C | 1C | 2C |
| Spring 2025 | 1C | 2C | - | 1C | 1C | 1C | 1C |
| Summer 2025 | - | - | - | - | - | 1O | - |
| Fall 2025 | 1O | 1C | 1C | - | 1C | 1C | 4C 1S |
| Spring 2026 | 2O | 1C | - | 1C | 1C 1S | 1C | 3C |
| Summer 2026 | - | 1O | - | - | - | 1O | 1C |
| Fall 2026 | 1O | 1C | 2C | - | 1C | 1C | 3C 1S |
| Spring 2027 | 2O | 1C | - | 2C | 1C 1S | 1C 1S | 3C |

Of 26 computational listings, 17 met in Chicago and 9 were listed online.
Eight of the nine online listings were CST 354. From Spring 2025 onward every
term listing CST 354 included at least one CST or CSIA restriction. Spring 2026
section BR lacks a restriction in its own notes. Section 98 says both "Online Course"
and "Face to Face" in different fields. The table follows the meeting location field.

For students coming from computing, Schaumburg listed CHEM 201 in both recent falls
and BIOL 202 the following springs. Spring 2027 also lists BIOL 301 in Schaumburg.
The computing degree map pairs fall CHEM 201 with spring BIOL 202. BIOL 202
also requires MATH 121, MATH 122 or MATH 231.

For the BIOL 301 alternative, the [undergraduate catalog](https://catalog.roosevelt.edu/undergraduate/courses/biol/)
lists CHEM 211. The Spring 2027 section lists CHEM 210 or CHEM 211 with a C- or
higher. Confirm eligibility for students with CHEM 210. CHEM 201 alone does
not qualify students for BIOL 301. In the second fall, BIOL 463 requires
BIOL 301 or equivalent preparation with a C- or higher. See the
[graduate course notes](https://catalog.roosevelt.edu/graduate/courses/biol/).

CHEM 211-20A met in Schaumburg in Fall 2024, 2025 and 2026. It required both
CHEM 201 and CHEM 202 and a linked lab. CHEM 211 is a prerequisite option for
BIOL 301, outside the proposed bridge list.

Both Schaumburg CHEM 201 offerings and the Spring 2027 BIOL 301 listing require linked
labs. BIOL 301 and BIOL 202 also overlap on Thursday mornings that spring. Confirm a
lecture-only registration arrangement before promising a six-credit science bridge.

## Source and counting method

On December 23, 2026, the course-finder-grid tools retrieved
[Roosevelt Course Finder](https://banner.roosevelt.edu/ssbprod/bwskzenr.P_CourseFinder)
results for CST, MATH, BIOL and CHEM. The eight Banner terms were 202510, 202520,
202530, 202610, 202620, 202630, 202710 and 202720.

[bridge_sections.csv](bridge_sections.csv) records all 62 three-credit listings,
including meeting details, prerequisites, cross-listings and notes. To repeat the review,
use `banner_http.download_subject` for each subject and term, verify the term heading and
use `banner_parser.load_and_parse_class_data_from_file` with an unrestricted `FilterSpec`.
Use the raw rows to retain online sections without meeting times. Match the seven course
numbers above and check Credit Hrs. and Notes in the original class boxes. Exclude separate
two-credit labs. Count each term and CRN once and use When / Where for location.
A reference in a cross-list alone does not count as a separate listing.

The results describe scheduled sections. They do not establish that a class ran,
that seats remain open or that Bioinformatics students qualify. Spring 2027 is prospective.
