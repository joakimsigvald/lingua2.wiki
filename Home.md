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

TODO
========
* More efficient and flexible pattern codes (8 bit word class, 24 bit modifier, incl. one bit ex/inc switch)
  - 1000...000 means any modifier(s), 1000...0001 means must include last bit (but possibly more)
  - 1111...111 means inclusive variable (include same as other variables)
  - 0111...111 means exclusive variable (do not include more modifiers than other variables)
* Optimize translator
* Standard variations for word-forms as rules, only record deviations in word lists
* Use machine learning (genetic algorithm) instead of handwritten patterns to score sequences
  - or A* search
* Other value-types than numbers, such as dates
* Add more words, modifiers and classes
* Handle back-refering prepositions
  - The *police* refused the protesters permit because *they* feared violence
  - The police refused the *protesters* permit because *they* advocated violence
* Handle forward-refering prepositions
* Handle synonyms
* Use neural network to select synonym
* Migrate to Azure
* Make tool for maintaining theasaurus and re-train neural network with new positive and negative example
* Allow to browse all examples and change examples
* Generalize to translate swedish to english
* Generalize to translate swedish to/from norwegian
* Add languages: German, finish etc.