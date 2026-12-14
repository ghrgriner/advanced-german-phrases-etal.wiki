### Limitations that are not likely to be addressed

1. Our personal deck has more example sentences than we have shared in this private deck. For example, this public deck should have no sentences that refer to living persons, and there are various other exclusions.

  - It's probably fair to say that the retained examples can be a little dry or dated. However, we have no plans to change the
    criteria we used to filter examples for sharing.
  - We have not replaced all such removed sentences in this public deck, and the result is that some notes that we study as cloze
    drills in our private deck are translation drills in this deck. We haven't decided whether to replace the missing sentences
    with sentences that meet the sharing criteria. Probably any work will depend on the frequency estimate of the phrases, where
    higher-frequency phrases will have more effort expended (see below for work in progress). 

2. Frequency estimates are derived from a sample of Wikipedia, and the language used in an encyclopedia differs from the language
   used in every-day life. 

### Limitations that might be addressed

1. The frequency estimates for the phrases were calculated in two stages. The first estimates were completed for
   for idioms in the German-language or English-language Wiktionaries in 2025. This
   results in n=504 notes whose phrases we consider to be 'high frequency' (count >= 10). The other estimates were created for this 
   project and another n=1315 'high frequency' notes were identified. The initial estimates have `rw_freq_src == 1`
   and the latter have `rw_freq_src == 2`. Note that some of the latter estimates probably need to be revised using
   manual review. These have `rw_freq_manrev == 'P'`. However, we do not have a time frame for this and may not do it.
   We did not calculate frequency estimates for phrases from _Deutsch im Blick_ / _Grimm Grammar_. We also did not
   calculate estimates for phrases unlikely to be seen in an encyclopedia. Among these exclusions are interjections,
   greetings, and phrases written in the first person (e.g., using 'I' or 'my') or that address another person (e.g., containing 'du' or 'Sie'). 

2. As mentioned above, in some cases we haven't shared enough fields to make a usable flashcard (`use_note == 'N'`). We currently handle this
   by excluding such notes from the deck. It may be better to put such incomplete notes in the deck. This will make it easier
   for users with no programming experience to fill in the missing information (if they want to). The down side is that
   users will have to delete or filter out such notes when studying if they don't want to make the updates themselves.