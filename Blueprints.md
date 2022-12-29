**Feel free to implement these ideas in your projects**; they're provided as a public service to slow down climate change via reducing energy waste due to inefficient implementations :)

## Nomenclature

### Notes vs. cards

A single Anki produces one or more cards; eg. a note of type `Basic (and reversed card)` produces two cards: a front-to-back card as well as a back-to-front one.

### Notes

To avoid confusion between notes (text files), notes (Anki notes inside text files) and notes (Anki notes), from here on out the three shall be referred to as follows:

* _source files_: text files of whatever markup format
* _notes_: Anki notes residing inside the source files
* _Anki notes_: always and only referred to using the combination of these two words

## Table of Problems (and their suggested solutions)

Getting notes from text files over to Anki requires solving the following problems; click to open the summaries.

<details><summary>0. Note creation</summary>

This topic is discussed at length later on; an example of a note is introduced here for reference.

For non-Zim-users: _anchors_ (`{{id: anchor}}`) can be created by typing `##anchor` (plus a word break); they appear in the GUI as a paragraph symbol, showing their id text on mouse-over, and are used here as a way to get around the lack of invisible comments. Other places to mostly-hide text include eg. image attributes; this too shall be configurable.

```
What lives in the chest and pumps all of your blood? {{id: anki-br}} @high_yield @exam_prep

How would you describe **the heart** in a game of Alias?
(sang to the tune of a certain cartoon theme song)
```

</details>

<details><summary>1. Specifying source files</summary>

This wheel doesn't need reinvention. We shall follow the UNIX philosophy and have existing tools (or in case of application-specific plugins, APIs) feed us; eg. `find ~/Notebooks/Example -name '*.txt' -exec zim2anki {} +` - as a bonus, we can make `find` (or the used VCS) limit us to files modified since last run, solving the disk IO bottleneck.

</details>

<details><summary>2. Locating notes</summary>

Assumption: files fit inside RAM. The plan is to treat source file(s) as lists of lines.

To locate the notes, we'll exploit their inherent weakness of _having to contain some sort of identifier to allow updating modified, existing notes_. Instead of pattern matching, we'll use string comparison to find lines containing a _trigger_, a short string found in every note. In case of the previous example, we could use `{{id: anki` - the `-br` is a _shorthand_ which explicitly tells us how to parse the note. Together, the combination of the _trigger_ and the _shorthand_ eliminate the CPU bottleneck. Result? Scanning [a hundred thousand lines in a second](https://www.youtube.com/watch?v=kRz8-EXlhBo).

<details><summary>A reference implementation</summary>

    def get_note_locations(lines: Iterable[str],
                           trigger: str) -> List[TriggerLocation]:
        """
        Finds the location of embedded Anki notes in a list of lines.

        See ``TestNoteLocating`` for examples.

        :var lines: iterable of lines (strings) to search for trigger
        :var trigger: string to look for

        :returns: locations as list of tuples of two integers:
            [(index of matching line, index of trigger in line),]

            eg. [(0, 0)] for ['{{id: anki']
        """
        loci = []

        for i, line in enumerate(lines):
            t = line.rfind(trigger)
            if t != -1:
                loci.append(TriggerLocation(i, t))

        return loci

</details>

</details>

<details><summary>3. Extracting note data (TL;DR)</summary>

Configurable regex to parse _shorthand_, Anki note id (acquired from Anki after first run) and hash, API for implementing different field parsers.

For compatibility, a regex-based one should be included; the performance should be much better since only a single one is ran per found note, and instead of parsing the whole file we can give `findall` start and end indexes (or rather provide it with a string containing those lines) based on the locations of the neighboring notes.

</details>

<details><summary>4. Markup conversion and media handling (TL;DR)</summary>
APIs for using 3rd party libraries; ship with simple 80/20 parser to avoid dependencies -- images, lists and basic rich text gets you pretty far. Media handling is trickily intertwined thanks to filenames; `base64` payloads are easily implemented, but wasteful. Need to ponder this during next sprint.
</details>

<details><summary>5. Storing (or updating) a note in Anki (TL;DR)</summary>

Anki-Connect enables total automation as well as the `guiAddCard` action which we'll use for turning text selections into notes (via a Zim custom tool). Errors should break the trigger, get logged, and optionally add a `@broken` tag OR eg. erase a nonexisting note id and re-add the note if given the `--force` flag.

We should have a layer of abstraction, _connectors API_, to enable easy switching of "backends".

</details>

<details><summary>6. Storing metadata between runs (TL;DR)</summary

Inline, inside the anchors/comments/image attributes --> no database --> nothing blocking running in parallel!

Example: `{{id: anki-br-1612345678901-d08e0e5f954210b96b65fa26607121ec}}` - contains Anki note id and hash of fields [and tags](https://github.com/FooSoft/anki-connect/pull/369) to skip unchanged notes; images shall their hashes and unique filename (returned by Anki on upload) crammed into their attributes (or into a comment next to them where available). Minimizing requests to Anki-Connect eliminates yet another bottleneck.


