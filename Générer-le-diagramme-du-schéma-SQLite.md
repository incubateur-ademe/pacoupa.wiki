## Instructions

- installer GraphViz: `brew install graphviz`
- aller dans le répertoire assets

```shell
sqlite3 pacoupa.db -init sqlite-schema-diagram.sql "" > schema.dot
dot -Tsvg schema.dot > schema.svg
```

Référence: https://gitlab.com/Screwtapello/sqlite-schema-diagram/-/tree/main
