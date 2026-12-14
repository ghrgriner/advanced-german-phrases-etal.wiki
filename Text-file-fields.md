Read the 'Deck contents' section of the repository [README](http://github.com/ghrgriner/advanced-german-phrases-etal#deck-contents) before reading this file.

## german_phrases_etal.tsv

The fields of `output/german_phrases_etal.tsv` are as follows:

- `note_id` - A unique random id for the note. It starts with either 
  'GPM' for notes from our main sheet or 'GPG' for notes from our
   German sheet.
- `sheet` - Either 'M' or 'G' depending on whether the note is from
   our 'Main' or 'German' sheet, as described in the previous section.
- `use_note` - Y/N flag we use the note in the provided deck (*.apkg format)
   The current criteria are:
   - `sheet == 'M'` and `en1` non-empty and number of tokens is
     equal in `de3` and `de3p` OR
   - `sheet == 'G'` and `gc_front != 'ST'` and (`en1` or `de_answer`) is not empty OR
   - `sheet == 'G'` and `gc_front == 'ST'` and (1) no example sentences
     (from author or external sources) are suppressed (except for those always on the
     back of the card), or (2) `en1` or `de_answer` is not empty
- `de1` - A semicolon delimited list of German lexical entries. These
   can be either the front or the back of the card, but in our personal
   study for `sheet == 'M'` we tend to use 'German -> English' only for
   lower-frequency items,
   and for simplicity the deck in '*.apkg' format always presents these
   as 'English -> German'. If German
   is the back of the card, it's useful to have a count of the expected tokens
   on the front and the file for making the deck has this in `n_de1`.
   For example, for our English-to-German cards, we usually have
   'English prompt' + '(part of speech)' + 'token count' on the front,
   along with a highlighted hint if that exists (see: `de1_hint`).
   - Note that for nouns and noun phrases (and the latter can be in this
     deck, we generally include the definite article in our personal deck for
     study and we do the same for noun phrases included here. 
     However, note the noun phrases will be in the Wiktionaries under
     entries without the definite article. Therefore, the `de_headword`
     field is used to give the headword for the entry (see below). The
     same is applicable for nouns declined as adjectives.
- `part_of_speech` 
   - **RW**: Idiom (Redewendung)
   - **CW**: Characteristic word combination
   - **E**: Expression
   - **N**: Noun
   - **V**: Verb
   - **SPR**: Proverb (Sprichwort)
   - **I**: Interjection
   - **O**: Numeral or similar
   - **A**: Adjective, adverb, adjectival/adverbial phrase, preposition,
            etc. Probably there are some things here where we were not
            consistent in using 'CW' versus 'A', but note that whether
            a lexical entry is a 'word combination' will depend on the
            language.
- `gc_front`: For notes where `sheet = 'G'`, this indicates what we use
   on the card front when we study.
   - **EN**: English translation of the headword
   - **DE1**: `de1` on the card front
   - **DE1O**: `de1` on the card front and any other rows are suppressed.
     In particular, this means our example sentences are only shown on
     the card back rather than on the front (with blanks).
   - **ST**: Neither `de1` nor its English translation is on the card
     front. The prompt is usually either (1) a different English sentence
     or phrase for translation or (2) a cloze drill with an example sentence, or
     (3) a German phrase with a highlighted word that should be replaced.
- `orig_gc_front` - The value of `gc_front` we use in our personal deck.
   We use this for housekeeping. Ideally, we would like `gc_front` to always
   equal `orig_gc_front`, but if we suppressed an example sentence, it's
   possible the card cannot be meaningfully studied without either
   `de1` or `en1` on the front. We therefore set `gc_front = 'DE1O'` for these notes.
- `de_answer`: German text for the back of the card. For some cards,  
   we study the card as 'German -> German' where the back is a synonym
   or (short) definition. Of course, this means the deck must have a 
   prompt indicating what answer is expected. We currently use in the
   provided deck the string '→D', '→E', or '→D/E' at the top of the card.
   This field is only used for `sheet == 'G'` and it is populated for
   100-200 notes. The contents are extracted from German-language Wiktionary.
   If this field is long, we sometimes highlight the key parts we use as
   the answer when we study in bold. This use of bold is not in the original
   Wiktionary page.
- `de_ans_ref_url` - URL to German-language Wiktionary page with the definition.
   This is a permanent link, that is, to a specific page revision.
- `de_ans_ref_dt` - Date of page version of `de_ans_ref_url` used.
- `de_ans_ref_sect` - Section of `de_ans_ref_url` used. See `ref_sect` for list.
   (TBD: move list to own wiki page.) 
- `de_ans_ref_more` - 'Y' or ''. This is 'Y' if there is more information
   in the section indicated in `de_ans_ref_sect` than was used in `de_answer`.
   In the premade deck, we use this flag to add an additional sentence to
   the footnote for the citation. For example, for the note 'dann und wann', 
   we set `de_answer = 'manchmal, ab und zu'`. But the Wiktionary page
   for 'dann und wann' lists 14 synonyms dutifully (but not very usefully)
   alphabetized. Therefore, we set this field to 'Y' for this note.
- `de3`: For `sheet == 'M'`, this is a semicolon-delimited list of other
   answers that should be produced when studying. In the deck provided in
   this repository, the tokens are split into up to five fields and each
   non-empty field becomes a row in a table on the card front and back.
- `de3p`: The prompt(s) for `de3`. This should be a semicolon-delimited list
   the same length as `de3`, but it isn't currently populated for all notes.
   This is often the English
   translation(s) of `de3` but it might be some other prompt like `change verb`
   (i.e., give a different verb where the meaning is the same).
- `wk_type_1`: This is either 'HW' or 'ENHW' if the idiom (phrase)
   exists in either the German-language Wiktionary or the English-language
   Wiktionary, respectively. It's populated for the notes that were
   extracted as high-frequency idioms. It may be populated for other notes
   as well, but it may also be missing in the latter cases even when a Wiktionary page exists.
   This applies to the first token in `de1`.
- `wk_title_1`: If `wk_type_1` is 'HW' or 'ENHW', this gives the headword
   of the Wiktionary entry.
- `wk_url_1`: If `wk_type_1` is 'HW' or 'ENHW', this gives the link
   to the Wiktionary page. This can be derived in Python from the previous two fields
   by reformatting the headword as: `title = urllib.parse.quote(headword.strip().replace(' ','_'))`
   and then appending this to `'https://de.wiktionary.org/wiki/'` or `'https://en.wiktionary.org/wiki/'`.
- `wk_type_2`, `wk_title_2`, `wk_url_2`: These are like the previous three fields, but for the
   second token in `de1`, if it exists.
- `related_entries`: This is an incomplete list of related entries (related phrases in this repo).
   It's derived using the `headword` and `related_headword` field from
   [this file](https://github.com/ghrgriner/german-idiom-freq/blob/main/output/redewendungen_final.txt)
   from our [german-idiom-freq](https://github.com/ghrgriner/german-idiom-freq) repo, with a few more
   manual additions. Basically, `related_headword` defines a cluster of related phrases, and for any
   phrase in this cluster we list the other phrases in this repo (determined using `wk_title_1` and
   `wk_title_2`. The current order is that `related_headword`
   is first (if listed) and the others are alphabetical. This is currently `/`-delimited, but will
   probably change to `;`-delimited in the next version.
- `see_also`: This is perhaps a bit more complete than `related_entries` but is currently only
   populated for `sheet == 'G'`. On a few notes, both `related_entries` and `see_also` is populated.
   These might be merged in the future. This was manually created for each note and so might not be
   symmetric, e.g., the note for 'X' might have `see_also == 'Y'`, but the note for 'Y' might not
   have `see_also == 'X'`. I've tried to limit the contents of this field to phrases in this deck,
   but some additional phrases might have slipped through. I usually don't give the meanings of
   the related entries in this field. Example: the note `auf freiem Fuß sein` has `see_also == 'jdn auf freien Fuß setzen'`
   and vice-versa. Sometimes I include entries in this field that have an unrelated meaning to the
   note. In that case, the entry is usually preceded by `compare to:` or `not to confused with:`.
   For example, for the note `sich jdm an den Hals werfen` ('throw oneself at sb') `see_also == 'compare to: etw am Hals haben'`.
- `rw_freq`: Frequency count for the idiom, if it was in the set of idioms analyzed for
   frequency.
- `rw_freq_str`: The count in a string format as `n_idint_[freq]`. This is always populated
   for idioms and other notes in the 'German' sheet. If the note was not an analyzed idiom,
   then `n_idint_nan` is used. The field only reflects frequency info for records where
   `rw_freq_src == 1`. This field is deprecated.
- `rw_freq_cat`: The frequency as a category: `n_idiom_lt10`, `n_idiom_10_50`, `n_idiom_gt50`,
   `n_idiom_None`. The value is `n_idiom_None` when `rw_freq_str == 'n_idint_nan'`.
   Note that the valid values all contain the string 'idiom' even for notes that are
   not idioms. We might correct this in the future.
- `rw_freq_src`: 1 or 2. 1 is for notes where we calculated the frequency estimate as in our [german-idiom-freq](https://github.com/ghrgriner/german-idiom-freq) repository. That is, 1 is used for idioms with entries in either the English-language or German-language
   Wiktionary as of 2025. The value 2 is used for frequency estimates that we created for this project using the same
   methodology as the repository, except we have not done any manual review and correction of the results.
- `rw_freq_manrev`: 'P' indicates that the frequency estimate probably needs manual review and correction for this
   note. For example, for the note 'Hausarrest geben (einem Kind)', the frequency was calculated by searching for the
   string 'Hausarrest' and forms of the verb 'geben'. However, this search is likely too broad as it will include
   house arrest given to adults as punishment. The code 'P' indicates 'Pending', but we might not perform this manual
   review ever. This field is only populated when `rw_freq_src == 2`.
- `de_headword`: If the headword was manually assigned, the manually assignment rules are provided.
   Generally, we attempt to assign a headword that will give a Wiktionary page
   with useful information, but this isn't always possible. See elsewhere (wiki page TBD) 
   for why a headword is useful. The format is usually 'headword\_prep:qual', where
   `headword_prep` is a string we will process using the same rules as `de1` to
   get the headword and 'qual' is a qualifier. The qualifiers have the following meaning:
   - **NOART** - `de1` has the definite article and the Wiktionary page does not
   - **BADX** - This is a catch-all meaning 'bad extraction', i.e., when the usual extraction
     rules applied to `de1` doesn't give the right headword. It's commonly used when the
     `de1` is 'sich' + 'preposition phrase' + 'infinitive', also such notes will then not
     make it into this deck, but it's used when the other codes don't apply.
   - **PART** - The `headword_prep` will give a headword that only has part of the meaning
     of `de1`. This is of limited usefulness. 
   - **SPELL** - Spelling variant of `de1`
   - **PL** - `de1` is the plural form and this is the singular form
   - **DE1** - This just gives the headword from `de1`. It's used when `de1` has more than
     one token. It's used for the tokens that don't need a manual correction.
   - other codes: - ⇐, ?, ∅: these are for internal use. Generally I use these to indicate there
     was no page found for the `de1`-extracted headword. '?' means I need to check still, '⇐'
     means the `de1`-headword is correct (maybe it doesn't match a page, but there are no typos).
     These values should be ignored by repository users (TBD: delete?).
- `dib_chapter_list` - A comma-separated list of the chapters and sections where one or more of
     phrases on the note can be found in 'Deutsch im Blick' or 'Grimm Grammar'. See [here](https://github.com/ghrgriner/deutsch-im-blick/wiki/Grammar-Sections-Included-With-Each-Chapter)
     for the meaning of the section codes.
- `de1_hint` - A hint for display on the card front. For `sheet == 'M'`, this is intended only
     if the card is studied where `de1` is the answer. For `sheet == 'G'`, the hint is
     probably best suited for studying the card in the direction indicated by `orig_gc_front`.

## german_phrases_examples.tsv

This file contains either complete example sentences from other sources
(Wiktionary, Wikipedia, or works on Project Gutenberg) 
or it contains other drills (which may use info from other sources or
may have been created by the repository author). These other drills
only occur for `sheet == 'G'` (because `sheet == 'M'` uses the `de3` and
`de3p` fields instead).

The idea is that the front of the card will contain `exc_template`
and the back will contain `exc_filled` and `exc_answer`. The example sentences are mostly fill-in-the-blanks
but the other content isn't.

The fields of `output/german_phrases_examples.tsv` are as follows:
- `note_id` - See `german_phrases_etal.note_id`
- `sheet` - See `german_phrases_etal.sheet`
- `ex_index` - An index number for the example. For `sheet == 'M'` this is either 1 or 2. For `sheet == 'G'` this is 1-4.
  This value is unique per `note_id`, but may not be a sequence number starting at 1.
- `de1` - See `german_phrases_etal.de1`
- `ex_hint` - A hint for completing the example sentence. The hint might be in English or German. Most notes don't
  have hints, though. The hint sometimes contains 'not: ' or 'omit: ' to indicate a reply that might work but
  isn't the expected answer. In this case, only part of the wrong answer is usually given. Example: for the 
  note `'die Nerven verlieren'`, the hint is `'not: den Kopf ...'`, because `'den Kopf verlieren'` would also work
  but is not the expected answer.
  (There is another note for studying `'den Kopf verlieren'`.) The hint also sometimes has bracketed text for
  words already in `ex_template`.  For example, for the note for `'das Genick brechen'`, the
  hint is `'[don't] break your neck'` because `'nicht'` is in `ex_template`.
- `ex_template` - The example sentence(s), where selected words are replaced by sequences of '\_' with length 3, 5, or 8. In particular, '\_\_\_' is used for short single words, '\_\_\_\_\_' is used for longer single words, and '\_\_\_\_\_\_\_\_' is used for multiple words.
  The general idea here is that we will combine this with `ex_answer` and use CSS to highlight the inserted words from `ex_answer`.
  We use '{' and '}' in the prompt to indicate other words that we want to highlight. In the deck, inserted answers
  get a color of `DarkBlue`.
  We also use '<<' and '>>' to surround words we want to highlight as a hint in the prompt and these hints
  get a color of `DarkRed`. We use these hints only rarely. Often we use them to highlight another verb in
  that indicates the verb tense expected in the answer.
    - For sentences from the 'Beispiele' section of the German-language Wiktionary,
      we include the leading number that indicates the definition. However, sentences from
      the English-language Wiktionary do not have such numbering, nor do sentences from other
      section of the German-language Wiktionary (e.g., translations when the headword is a foreign language).
    - Sentences taken from Wikipedia of Project Gutenberg use some basic HTML for formatting,
      such as `<b>`, `<i>`, `<li>`, `<ul>`, `<br>`. Hyperlinks in Wikipedia text are not preserved.
- `exc_template` - Like `ex_template`, but replaces `<<`/`>>` and `{`/`}` with css styling using CSS classes
  `prompt_hint` and `highlight`. 
- `ex_answer` - The words from `ex_template` that we replaced by blanks. The delimiter is '...' (three characters, not one).
   Each token may contain one or more words. This field may contain bracketed text that won't be used when filling 
   in the blanks. This is because sometimes we use blanks to replace only parts of words, but we think it's better
   not to have word fragments in this field. We also sometimes use the bracketed text to give alternate answers or
   alternate parts of the answer. For example, this field is `Sag [o. Gib] ... Bescheid` for the note for
   `Bescheid sagen`. Lastly, we sometimes put items in brackets so that the whole phrase being studied is in this
   field, e.g. `lang [und] ... breit`.
- `exc_answer` - The answer (`ex_answer`) with CSS styling applied (see `exc_template`).
- `ex_filled` - The filled example. That is, the blanks in `ex_template` are filled by the tokens in `ex_answer`.
   Bracketed text is removed from each token before filling the answer.
- `exc_filled` - The filled example with CSS styling applied (see `exc_template`).
- `rec_type` - Either 1 or 9. 1 = full example sentences with citation, 9 = other.
- `ref_src` - Reference source. This takes values: 'deWP' (German-language Wikipedia), 'deWK' (German-language Wiktionary),
     'enWK' (English-language Wiktionary), 'PG' (text from a work on Project Gutenberg), or '' (no citation).
     Note that this will not be empty when `rec_type == 1`, and it's possible this is not empty for `rec_type == 9`. 
- `ref_url` - A URL that links to the source from which `ex_template` was taken. Note that if the source was Wiktionary
          or Wikipedia, we provide a link to a specific page revision and not to the current page.
- `ref_dt` - If the example source is Wiktionary or Wikipedia, this is the date of the page revision used.
             If the example source is Project Gutenberg, this is the date we retrieved the text.
- `ref_sect` - Most of the text taken from Wiktionary are example sentences from the 'Beispiele' section.
  In cases where information is used from other parts of the page, we note the section here. It also has other
  qualifying information about the reference.
  - RWDEF - Idiom and its definition taken from 'Redewendungen' section
  - BD - definition from 'Bedeutungen' section
  - RW - Idiom taken from 'Redewendungen' section (but no definition or definition not taken)
  - RWEX - Complete example sentence taken from 'Redewendungen' section
  - SYN - Synonym(s) taken from 'Synonyme' section
  - SPR - Proverb taken from 'Sprichwörter' section
  - SW - Similar word(s) taken from 'Sinnverwandte Wörter' section
  - WB - Word taken from 'Wortbildungen' section
  - PG - Page title
  - CW - Characteristic word combination taken from 'Charakteristische Wortkombinationen' section
  - PART - This indicates that the example text is just a small piece of the full sentence.
    Studying small pieces is useful, because many of the sentences (especially from Wikipedia) are quite long.
    This is also used when the example text is a minor variant of the sentence fragment.
  - BACK - Indicate the example sentence should only be presented on the back of the card. However, note that
    the Anki deck in the repository currently doesn't respect this, but we do intend to use it in the future.

## project_gutenberg_refs.tsv

If `german_phrases_examples.ref_url` contains 'gutenberg', then the citation details, when available, are in this file.
The fields are:
- `url` - See `german_phrases_examples.ref_url`
- `author_full` - The author's full name, or at least the full name as listed in Project Gutenberg which
   might use a middle initial or sometimes even an initial in place of the first name. 
- `author` - The author's name using the full last name and initials elsewhere. This is used when building
      the citation for display in the card.
- `translator_full` - The translator's full name, if applicable and available. There are several works where
      the work was not originally written in German but no translator was listed in Project Gutenberg.
- `translator` - The translator's name using initials.
- `title` - The title of the book or story. If this is a story in a larger collection, the title of the
            collection is in `book`.
- `book` - See `title`
- `year` - Copyright year. Rarely, the year is taken from the German Wikipedia article, in which case
      '[deWP]' is added to the year. Rarely, the exact year isn't given, in which case we sometimes
      put '<=[author's death year]'.
- `volume` - Volume, if applicable.
- `edition` - Gives the 'Auflage' or 'Tausend', if available. We use `'NO INFO'` if no information was
      available in Project Gutenberg.
- `publisher` - Publisher
- `city` - City
- `citation` - The formatted citation for display in the card with simple HTML for italics and the hyperlink.
     The fields used are `author`, `title` (italicized), `translator` (if applicable/available), `city`,
     `publisher`, `year`, `ref_url` (hyperlink).
