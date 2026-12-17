# Zoterify

Turn the plain-text citations in a Word document into live Zotero citations,
matched against your own `zotero.sqlite`, and get the document back with every
change tracked for review. Nothing is uploaded.

**On the web:** <https://kvotab.se/zoterify.html>

This repository holds Zoterify on its own: the page `zoterify.html` and its
folder `zoterify/`, with the files of the site that they use, at the same paths
as in [kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io),
the site's own repository. It is made from there by a script, so changes and
issues go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/zoterify.html>.
[zoterify/README.md](zoterify/README.md) says more: what is in the folder, and
how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
