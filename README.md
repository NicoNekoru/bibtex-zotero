Compatible with [Better BibTeX](https://retorque.re/zotero-better-bibtex/) keys. Without BBT, makes `etal` more reliable for BibTeX than the [default CSL](https://github.com/citation-style-language/styles/blob/master/bibtex.csl).

My Better BibTeX formulaa:
```ts
(auth(0,1) + (auth(0,2) ? '_' + auth(0,2) : '') + (auth(0,3) ? '_etal' : '')).fold.replace(/[^a-z0-9_-]/gi, '') + '_' + year
```
