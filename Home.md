# Table of Contents
1. [Topic Title 1](#Topic-1)
2. [Topic subtitle 2](#topic-2-tables--formatting)

# Topic 1
Here is the body of a first paragraph. 

<!-- HTML-style comment -->
[Alternate comment style]: # (This could also have text, as this entire line is a "malformed Markdown reference link" per Google AI search.)

As the Markdown editor lacks an apparent "Table" button, we have to construct it using specific syntax. 

[Back to top](#top)

## Topic 2: Tables & Formatting
<!--Strictly following Jordan's example:-->
|col1|col2|col3|
---|---|---
|alpha|bravo|charlie|

|long name 1|long name 2|long name 3|
|:-|:-:|-:|
|data1|data2|data3|
<!--This is probably worse for readability but sucks less in any other practical sense.-->

***

Example: 
<!-- Note in this case that no outside pipes are used yet the table is drawn correctly. This'll do for banging out text, but is probably worse for readability. -->
Info type|Description
-|-:
Concept|"What is this?"
Task|"How do I do this?"
Reference|Add'l info, such as table of ref. vals.

***
[Back to top](#top)

### Heading 3
From the [cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet "Adam P's Markdown Cheatsheet"), we can learn a couple tools not yet presented in Jordan's lessons. 
```python
# We can use the syntax ``` followed by the name of a programming language (or nothing) to open a code block. 
# If supported, our Markdown will have syntax highlighting matching the given language. 
# We close this with another ``` after the code. 

greeting = "Hello world!"
print greeting

testSum = 1 + 1 + 2 + 3 + 5 + 8 + 13
print testSum
```
[Jump to footer?](#bottom)

<!--Some LaTeX which GitHub can support via MathJax-->
$$
T_{n} = \frac{n(n+1)}{2}
\\\\
\sum_{k=0}^{\infty} x^k
$$

[Back to top](#top)

#### Heading 4

Sample text followed by two spaces!  
[![YouTube link test](http://img.youtube.com/vi/Q6MemVxEquE/0.jpg)](http://www.youtube.com/watch/Q6MemVxEquE)

Sample text followed by two newlines!

[![YouTube link test](http://img.youtube.com/vi/Q6MemVxEquE/0.jpg)](http://www.youtube.com/watch/Q6MemVxEquE)

[Back to top](#top)


<a id="bottom"></a>