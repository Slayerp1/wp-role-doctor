# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Let extra dangerous capabilities come from a file

Title: Add a --dangerous-caps-file flag

Description: Add a `--dangerous-caps-file` flag taking a
file of extra dangerous capability names, one per line,
so a site owner can flag plugin capabilities they
consider dangerous alongside the built-in 17, for
example `edit_users` or `manage_woocommerce`. The
file only adds to the set, never replaces it, and a
capability listed in the file is checked exactly like
a built-in dangerous one: it fails on a custom role
and never fires for a built-in role holding it as
part of its core default. Blank lines and lines
starting with `#` are ignored. A missing or
unreadable file is an error, exit code 2.

Difficulty: Easy

Acceptance criteria: the sample file with a file
listing `edit_users` shows two more
dangerous-capability findings than the default run,
one for the seo_editor role and one for the
content_manager role, because both hold edit_users;
with an empty file the sample counts are unchanged;
the README flags table and CHANGELOG gain the new
flag; a test checks both cases.

## 2. Show how stale each role is in the role table

Title: Add a modified age column to the role table

Description: Add a `modified` column to the role
capability table showing how many days ago each
role was last modified, counted from --as-of, so a
site owner can see at a glance which roles are old
without reading the stale findings. A role with no
modified date recorded shows `(unknown)`. The
column appears in text output and in JSON as
`modified_days`, null when unknown.

Difficulty: Easy

Acceptance criteria: the sample file shows
seo_editor with 370 modified days and old_role_b
with 366, counted from --as-of 2026-12-06; the
clean file shows 5 for every role; a role with a
blank modified date shows `(unknown)` in text and
null in JSON; a test checks both.

## 3. Warn on custom roles that duplicate a built-in role

Title: Flag custom roles whose capabilities match a built-in default

Description: Add a `role-clone` warning for a custom
role whose capability set is exactly equal to a
built-in role's core default set, so a copy of
Editor or Author made under a new name is easy to
spot and remove. The finding names the built-in
role it duplicates. A custom role that only
differs by legacy level entries still counts as a
clone, since those grant nothing. A custom role
with one capability more or fewer is not flagged.

Difficulty: Easy

Acceptance criteria: a test builds a CSV with a
custom role holding exactly the 26 Editor
capabilities and checks it gets one role-clone
warning naming Editor; the same role with one
extra capability gets none; the sample file
counts are unchanged, since no sample custom role
matches a default set; the README checks table
and CHANGELOG gain the new rule.

## 4. Accept comma-separated capabilities too

Title: Let the capabilities column use commas as well as semicolons

Description: Accept a comma-separated capability
list in addition to the semicolon-separated one,
so exports that join capabilities with commas
parse the same way. When a capabilities cell
contains both separators, split on both. A
capability name containing a comma inside quotes
is already handled by the CSV reader, so no
special casing is needed there. Capability names
are still lowercased, stripped, and deduplicated.

Difficulty: Easy

Acceptance criteria: a test builds a CSV with one
role using `read,edit_posts` and one using
`read;edit_posts` and checks both parse to the
same two capabilities; the sample file counts are
unchanged; the README input format section notes
both separators.
