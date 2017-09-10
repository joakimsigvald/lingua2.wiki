DONE
========
* Codify translation into token/wordclass/modifier's as compact as possible
* Handwrite patterns for scoring (negative and positive); add sum of matching score for total score of each sequence
make sure definite possessive tests pass
* Handle double-nouns not in the dictionary (e.g. web page = webbsida)
* Add adjectives
* Add verbs present

TODO
========
* Other verb forms (active present, past, future)
* Use neural network instead of handwritten patterns to score sequences
* Add more words, modifiers and classes
* Handle reordering of words
* Handle back-refering articles
* Handle synonyms
* Use neural network to select synonym
* Make tool for maintaining theasaurus and retrain neural network with new positive and negative example
* Allow to browse all examples and change examples
* Generalize to translate swedish to english
* Generalize to translate swedish to/from norwegian
* Add languages: German, finish etc.