IN PROGRESS
========
* Keep pattern that improves total deficit, even if for other than latest test case - to enable unlearning suboptimal patterns

TODO
========
* Organize sequences as tree, so patterns are only applied to separate branches
  - remember tree and add patterns for next token in each step + remove unused branches
* Special handling of references: assign each reference to one noun and copy modifier from that noun
  - find all possible reference assignment, assign scores based on proximity (distance, modifications) and choose the one with lowest score 
  - The *police* -refused the protesters +permit because *they* -feared -violence
  - The police -refused the *protesters* +permit because *they* +advocated -violence
* Standard variations for word-forms as rules, only record deviations in word lists
* Handle synonyms
  - make sparse 2D-grid with all words: 0-1 for possibility that word A occur in combination with word B
  - after selecting grammatical sequence, take all possible combinations of synonyms and compute maximal likelyhood
* Other value-types than numbers, such as dates
* Learn words by mapping unknown words to grammatical form in known sequence
* Use neural network to select synonym (add flawor to words)
* Migrate to Azure
* Make tool for maintaining theasaurus and re-train neural network with new positive and negative example
* Allow to browse all examples and change examples
* Generalize to translate swedish to english
* Generalize to translate english to/from third language
* Add more languages and translate frmo/to all possible pairs

DONE
========
* Wildcards for wordclases (except first and last)
* Give up learning after limited amounts of tries
* Look all the way back, only apply horison forward
* Refactor and document translator/learning
* Add perfect preteritum forms for 1st/2nd/3rd/pl before perfect form
  - make variatinos syntax more compact by allowing use of a number for count of variatinos of same form
    e.g. |||| -> 4|, :_t||| -> 4:_t
* Capitalizer
* More flexible modifier codes - 10 bit modifier + one modifier switch:
  - 0000...0XX means must include exactly X / pattern: pq
  - 1000...0XX means must include at least X / pattern: pq*
  - 1000...000 means matches any modifier(s) / pattern: *
* Codify translation into token/wordclass/modifier's as compact as possible
* Handwrite patterns for scoring (negative and positive); add sum of matching score for total score of each sequence
make sure definite possessive tests pass
* Handle double-nouns not in the dictionary (e.g. web page = webbsida)
* Add adjectives
* Add pronouns
* Add verbs present
* Add verbs present participle
* Add verbs past
* Log reason for choosing a particular translation
* Handle reordering of words
* More verb forms (past, future)
* Pronouns
* Prepositions
* Conjunctions
* Put configurable parts (theasurus and grammatical rules) in files separate from the code
* Put test cases in files separate from the code
* More efficient pattern codes (5 bit word class, 11 bit modifier, overloaded for different word classes)
* Simpify & optimize translator
  - move merging of conjunctinos and compounds to same place before evaluation
  - convert to codes as early as possible in the process and use final code sequence to select translations from original tree
* Use search/machine learning instead of handwritten patterns to score sequences
  - optimice training (test cases in optimal order, test recently failed cases first, during training: put failed tests last in list until next failed test has already been postponed)
  - save reordered test cases and learned patterns after success
  - learn reordering-patterns
  - Save learned reorderings
