## Mathematical Formulas (KaTeX)
For in line formulas: ```$your formula in latex syntax$```   
For block formulas:
```
$$
your formula in latex
$$
```

## Diagram and Flow Chart (Mermaid)
To create a [mermaid](http://mermaidjs.github.io/) diagram:

~~~
```mermaid
DIAGRAM CODE
```
~~~

## Plots (Charter)
To create [charter](https://github.com/mandarancio/charter) plots:

~~~
```charter
PLOT CODE
```
~~~

## External files and references 
To work with big document (e.g. a thesis or a book) is often simpler to split the work in multiple files (as LaTeX users do) for this reason **Marker** added two new tokens to **Markdown**:

 - ```@include(path)``` include an external file at the current line is inserted
 - ```@bib(path)``` load the footnotes reference of an external file

You can use absolute or relative path and this is an example of a multi file markdown file:

```markdown
# Book Title
**Author Name**

@include(chapter1.md)

@include(chapter2.md)

Some text before the next document.

@include(chapter3.md)

@bib(references.md)
``` 

