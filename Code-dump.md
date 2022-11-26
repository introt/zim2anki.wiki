As the publishable rewrite of my current tool isn't nearing completion any time soon, I feel it's appropriate to share some pieces to code that those interested might find helpful in their own endeavors.

Todo: the file hash based conditional image updater/uploader is at least worth dumping; many x2anki tools lack media support.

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