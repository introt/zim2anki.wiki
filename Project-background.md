## The problem(s)

* Notes and flashcards live in separate worlds
  * Flashcards need context
  * Duplicated information is hard to update
  * etc
* Existing tools for note extraction have problems of their own
  * Often tied to a single, non-compatible format
  * Reliable detection of modifications requires addition of identifiers to source files, and thus can't be ran on exports
  * In addition to the above, the top result for "text to Anki" on GitHub searches for notes by running multiple regex patterns per file (slow by default and bogged down further by adding more patterns for different note types) _and_ has been abandoned
    * Other projects tend to either target non-plaintext formats or output files that require an extra step to import
* I need a learning project

## The solution: yet another tool

* Aim for extensibility, being reusable as a library for other projects
  * `zim2anki` is the name of the executable; library name TBD
  * Lessen maintenance burden by limiting scope of the core project
* Further rumination over at [[Blueprints]]