As the publishable rewrite of my current tool isn't nearing completion any time soon, I feel it's appropriate to share some pieces to code that those interested might find helpful in their own endeavors.

Todo: the file hash based conditional image updater/uploader is at least worth dumping; many x2anki tools lack media support.

# Anki Card template hacks

These work independently from z2a.

## "Mini-cloze" using CSS

Many x2anki tools have a way of turning highlighted text into [cloze deletions](https://docs.ankiweb.net/editing.html?highlight=cloze#cloze-deletion). However, these require using a special note type, or a plugin like [Cloze Anything](https://github.com/matthayes/anki_cloze_anything).

An alternative, which I haven't come across elsewhere, is to use CSS styling to hide the text. The following CSS, based on [this StackOverflow thread](https://stackoverflow.com/questions/28615544/how-to-create-spoiler-text), will hide the text while answering, and reveal it while grading.

Template > Styling:
```css
mark { 
  color: black; 
  background-color:black;
}
```

Template > Back Template:
```html
<style>mark{background-color:yellow}<style>
```

You can add the following to Template > Styling to reveal a single hidden segment by moving the cursor over it (`hover`) or via clicking it (`active`; helpful on mobile devices).

```css
mark:active, mark:hover { 
  background-color:yellow; 
}
```

The same principles apply to any style-able HTML tags, such as `<b>` and `<i>` which, unlike the `<mark>` tag (introduced in HTML5; Anki's editor still uses `<span>`), are available via most note creation means. You can combine multiple such stylings with multiple card templates to selectively hide text formatted in a certain way.

Here I've opted to put the CSS into the Styling template instead of the Front template, but nothing stops you from putting it there either directly or by using custom fields ([note fields can be used inside the HTML code](https://stackoverflow.com/questions/70726981/conditional-formatting-of-anki-deck-class-style-with-javascript-based-on-a-hidde/74583433)). You can also substitute `mark` with `{{field name}}` in the CSS to select which formats to apply the style to (if any) using a custom field - just remember to wrap the whole thing with `{{#field name}}` and `{{/field name}}` to avoid errors when the field is empty!

# JSON stuff

## JSON-based configuration including regex-patterns

```python3
def deserialize(obj: Any, regex: bool = False) -> Any:
    """
    Recurses into dictionaries and/or lists and compiles `re` patterns.

    :var obj: Any object.

    :returns: A copy of given object
      where all `str` values with keys ending with 'pat'
      are replaced with corresponding `re`.Pattern objects.
    """
    t = type(obj)
    res = t()
    if t == str:
        if regex:
            return re.compile(obj)
        # optimize for strings :)
        return obj
    if t == dict:
        for k in obj:
            res[k] = deserialize(obj[k], regex=str(k).endswith('pat'))
        return res
    if t == list:
        for i in obj:
            res.append(deserialize(i))
        return res
    return obj
```

It's used in the configuration objects' initialization like so:

```python3

# class Config:
#     def __init__(json=None):
        if json:
            from json import loads
            ops = deserialize(loads(json))
            for key in ops:
                assert type(key) == str and not key.startswith('_')
                self.__dict__[key] = ops[key]
```

For the other way around, dumping regex patterns can be accomplished as follows:

```python3
# class Config:
    def __str__(self) -> str:
        # TODO: include docstrings?
        from json import dumps
        return dumps(self.__dict__, default=lambda a: a.pattern, indent='\t')
```

# Anki2Zim

## Create Zim pages documenting note models

Depends on [anki-connect#363](https://github.com/FooSoft/anki-connect/pull/363) && the `invoke` method from anki-connect's README.

```python3
def fields_n_descs(modelName: str): -> dict
    return dict(zip(
        invoke('modelFieldNames', modelName=modelName),
        invoke('modelFieldDescriptions', modelName=modelName)
    ))


def document_model(modelName: str = 'Basic'): -> None
    print(f'===== {modelName} =====')
    print()
    
    for n, d in fields_n_descs(modelName).items():
        print(f'=== {n} ===')
        print(f'{d}')
        print()
```