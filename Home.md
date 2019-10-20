# Welcome to the Blapy wiki!

# Miscellaneous
## Mustache

* https://mustache.github.io/mustache.5.html

### How to render my data that contains html in mustache

Instead of using {{myContent}} that will escape the html entities, you can use {{{myContent}}} that will not escape the html entities.

### How to show content according the status of this content

```javascript
{{#content}}
Contenu: {{{content}}}
{{/content}}
{{^content}}
Pas de contenu...
{{/content}}
```