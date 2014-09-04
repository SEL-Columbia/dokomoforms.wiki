## Overview &amp; Philosophy

This particular schema is purely about data type validation that can be impemented in SQL/relational db logic, not business rules pertaining to the validity of the submissions.

*e.g.*, as far as this schema is concerned, an integer answer to the question *How old are you?* is __valid__, even if it is 500, 1,000, or some other impossible human age.

It is the responsibility of logic layers that write to or read from this schema to apply those rules (see also the proposed <tt>field_types</tt> table).

## Follow-up Actions

- [x] Review [ODK supported Questions and Types](http://xlsform.org/#question%20types) to make sure we have covered all the types, cases, and metadata

<blockquote> ODK has some geolocation types... otherwise looks fine. </blockquote>

- [x] Collapse the <tt>answer_checkbox</tt> and <tt>answer_pick_choice</tt> tables into a single table, while preserving the same constraints

- [ ] Consider removing the <tt>answer.question_type_name</tt> column, since it appears to be a redundant constraint

<blockquote> This is a way to make many of the constraints work, since you can't query another table in a SQL table constraint. An alternative is to write a bunch of functions and call them in the constraints. We just need to decide whether it's better to avoid using functions.</blockquote>

- [x] Add a ~~<tt>field_types</tt>~~<tt>question_variety</tt> table to log the visual representation of a question in the UI/form editor, as well as other metadata

<blockquote> Done (note the name change). </blockquote>

- [x] Allow multiple choice questions to be answered with values that are not pre-defined in a finite set of possible answers

<blockquote>Note the <code>allow_multiple</code> field in the <code>question</code> table.</blockquote>

- [ ] Add datetime columns to each table: a default <tt>created</tt> field, with an optional <tt>updated</tt> field

- [ ] Since submissions can occur at two different times (*i.e.*, in the field with no internet connectivity, and to the database server, later), the <tt>submission</tt> table shall have an additional column capturing the <tt>field_submission_time</tt>, captured by the client regardless of internet connectivity

<blockquote> Some sort of auto-updating time column seems to be a bad idea in PostgreSQL (<a href="http://stackoverflow.com/a/12755522">http://stackoverflow.com/a/12755522</a>). We can add a column that defaults to `NOW()` if we want, but that will only work for inserts, not updates. </blockquote>

## Open Questions

* We are assuming that gps capture happens when an entire survey is submitted, even though individual questions may have been answered in different locations. Is this the correct/canonical/expected behavior?