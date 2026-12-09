The counts below are for the data in the v2026.12.09 release.

```
-----------------------------------------------------------
Sheet == M:                                            1564
    and (en1 not blank                                 1492
    and (de3p right length (*)                         1470
    and (any example [ex])                              940
    and (any public ex))))                              844
-----------------------------------------------------------
Sheet == G:                                            2453
    and ((gc_front != ST                                926
    and (en1 or de_answer) not blank) (*)               794
     or ((gc_front == ST                               1527
       and (no suppressed non-exs                      1238
       and (at least one front public ex/non-ex         970
       and (all front ex/non-ex are public))))) (†) (*) 933
Sheet == G and gc_front == ST and 
    (en1 or de_answer) and not prev row (‡) (*)         477
-----------------------------------------------------------
Total notes in repo                                    4017
Total notes in _deck.tsv: (sum rows with (*))          3674
Total (*) with at least one public example             2113
Total English not blank                                3098
-----------------------------------------------------------
```

Notes: 
- `de3p right length` means `de3` and `de3p` have the same number of tokens
- `ex` in the table above refer to example sentences from external sources
    (Wikipedia, Wiktionary, Project Gutenberg, Deutsch im Blick).
  `non-ex` refers to all other records in the `german_phrases_examples.txt` file.
  The latter are typically a short translation prompt or cloze drill on text
  created by the repository author.
- `front ex` and `front public ex` refer to examples on the card front.
  Non-public examples on the card back don't affect whether a note is included
  in the deck.
- (†): for this criteria, we also have a way of flagging in our raw data
  whether an example is 'extra'. Such 'extra' examples are ignored when determining
  whether this criterion is met. These extra examples have `ref_sect == 'XTRA'` but
  they might not appear in this repository as there would be no reason for us to
  use this code
  for a public example. This gives us the ability to use an example we like on
  the card front in our private deck even if we don't share the example publicly.
- (‡): these cards are then studied as type 'EN', 'DE1', or 'DE1O'. This is set by
  manual assignment in the raw data. If the override type is not set, 'DE1O' is used.
