# Notes to help Quinn with end-of-file bug

## RegEx 
Tested on [sample.md](https://github.com/therden/ankcompiler/blob/main/tests/decks/sample.md) file at [https://regex101.com/](https://regex101.com/)

### Anki card contents
"(?:---\n\s*\n+(.(?:.|\n)+?.)\n\s*\n---\n+)"gm

### Anki card UID
/(?:\[\^uid\]\: )([A-Za-z0-9]*)\n/gm

### Anki card tags
/(?:\[\^tag\]\: )([A-Za-z0-9]*)\n/gm

