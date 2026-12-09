The repository provides a pre-made Anki flashcard deck in .apkg format.
A text file with the notes, a list of the field names, and the card front template, back template, and styling
are also provided in the src/ directory for users that don't want to use the premade deck.

The following principles are used in the card layout:

* Cards contain a table of prompts to be answered with two columns. The table always has the same number of rows on the front and the back. The right column is always empty on the card front and the fronts are in the left column. On the back of the card, the answers are on the right side. 
If the left side had fill-in-the-black prompts, these are filled in. Otherwise, the left side
on the back is the same as the left side on the front.
* Before the table is a line indicating whether the response for the primary answer is expected
in English or German or both.
* The layout of the first table row on the card front and back depends on `gc_front` and whether
  `de_answer` is empty. The first row always contains `part_of_speech` and `de1_hint` (the latter
   if non-empty). If `de1` is not on the card front, the number of tokens in `de1` is also shown.
   The other fields on the card front and back are as follows
  - `gc_front == 'EN'`: front = `en1`, back = `en1` and `de1`
  - `gc_front == 'DE1' or 'DE1O'`: front = `de1`, back = `de1` and `en1` and/or `de_answer`
  - `gc_front == 'ST'`:  front = empty, back = `en1` and `de1`.
* The secondary prompts and answers in `de3p_[X]` and `de3_[X]` are always in the table if not empty.
* The secondary prompts and answers in `exc_template_[X]` and `exc_filled_[X]` will be either in the table (on both front and back) or `exc_filled_[X]` will be after the table (on both front and back). A row is after the table if `sheet == 'M'` or `gc_front == 'DE1O'` or if `ex_ob_[X] == 'Y'`, where
`ex_ob_[X] == 'Y'` if and only if `ex_ref_sect == 'BACK'`. Rows in the table have `exc_hint_[X]` after the template
on both the card front and back. Rows after the table do not present `exc_hint_[X]`.
* Footnotes are added to the card bottom on the back if `de_ans_cit` or `ex_cit_1-ex_cit_4`
  is not empty. The footnote characters used are `[*]` and `[a]-[d]`. There may be
  gaps in the sequence. That is, if `ex_cit_1` is empty, then `ex_cit_2` still uses 'b'
  as the letter for its footnote. If `dib_chapter_list` is not empty for the note, then
  a footnote at the bottom is also created giving information about Deutsch im Blick and
  Grimm Grammar.

## Technical notes

In our private deck we initially implemented such a table by building in Python code. However,
in hindsight, we feel it's better to build the table in the card template. This keeps the
Python code we need to share in `src` relatively simple (although the card front and
back template are more complex). We also think it gives more users the ability to customize the
card appearance. 

We only use the Anki commands `{{#var}}...{{/var}}` and `{{^var}}...{{/var}}` to perform
conditional logic in the card templates. This makes them a bit clunky. We try to keep
things organized by using long lines, so we can easily confirm that each of the four or five rows that should do the same thing are using the same syntax. We therefore recommend users edit these templates in an external text editor instead of attempting to edit them directly in
the Anki window.