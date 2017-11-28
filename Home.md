IN PROGRESS
========
* Use search/machine learning instead of handwritten patterns to score sequences
  - learn reordering-patterns

TODO
========
* Standard variations for word-forms as rules, only record deviations in word lists
* Handle back-refering pronouns (add attributes to words (positive/negative, active/passive) and use MAchine learning with tensor flow)
  - The *police* refused the protesters permit because *they* feared violence
  - The police refused the *protesters* permit because *they* advocated violence
* Handle forward-refering pronouns
* More flexible modifier codes - 10 bit modifier + one modifier switch:
  - 0000...0XX means must include exactly X
  - 1000...0XX means must include at least X
  - 0111...111 means must include all modifier(s) / alt. variable: all modifiers with this pattern must be same
  - 1111...111 means matches any modifier(s)
* Other value-types than numbers, such as dates
* Add more words, modifiers and classes
* Handle synonyms
* Learn words by mapping unknown words to grammatical form in known sequence
* Use neural network to select synonym (add flaworto words)
* Migrate to Azure
* Make tool for maintaining theasaurus and re-train neural network with new positive and negative example
* Allow to browse all examples and change examples
* Generalize to translate swedish to english
* Generalize to translate english to/from third language
* Add more languages and translate frmo/to all possible pairs

DONE
========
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