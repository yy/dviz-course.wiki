# Helpful Links

- [SpaCy Github Page](https://github.com/explosion/spaCy/issues/1138)

# Suggested Solution

- Not using the short cut, but use the whole name such as `import en_core_web_sm`, then `nlp = en_core_web_sm.load()`
- Or simply call the original name to load: `nlp = spacy.load('en_core_web_sm')`