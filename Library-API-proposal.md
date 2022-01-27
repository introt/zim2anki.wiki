```python3
from libz2a import connectors

# defaults can be set via a config
# includes loading connector and format plugins
connectors.load_config('~/.config/z2a/config.py')

# defaults can be overridden via kwargs
zim_connector = connectors.get_connector('dir', format='ZimWiki')
anki_connector = connectors.get_connector('Anki-Connect', cache=True)
csv_connector = connectors.get_connector('csv')
apkg_connector = connectors.get_connector('apkg')


# 's' for sync (source), updates metadata in source when notes are modified
with zim_connector.open('~/Notebooks/School', 's') as source:

    source
    # <DirectoryConnection with 1000 files>

    # overrides profile set in config (if any)
    destination = anki_connector.open(loadProfile='user1')

    for note in source:
        # sync is one-and-a-half-way;
        # - new notes are added to destination and (may) get id back
        # - existing notes are updated to reflect source
        # - duplicates are logged and marked as such in the source
        destination.sync(note)

# (modified) files are (re)written automatically as the context closes

with apkg_connector.open('~/new.apkg', 'x') as destination:
    # read-only file-based connections don't need to be closed
    for note in csv_connector.open('~/Documents/language.csv', 'r'):
        # in this example csv, notes deemed ready for action
        # have text in the cell corresponding to the field 'ready'
        if len(note.fields['ready']) != 0:
            destination.add(note)

```

`DirectoryConnection` recurses into the given directory on initialization, gathering up a list of files. Alternatively, it can be initialized with a list of file paths. When iterated over, it goes through said list, opening one `FileConnection` (a subclass of `LineConnection`) at a time, returning the notes contained therein one by one.

The notes update their source when modified (eg. when new notes get an id). In the above example, the connections close after any modifications have taken place, but what should happen when this is not the case? File-based notes could raise a `ConnectionError`, while ones from eg. Anki via Anki-Connect could just hold onto their connection (unless cached?).

Note templates are defined in the config, and their existence is verified per connector when that connector is created.