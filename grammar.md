# Grammar

Based on [https://www.cs.rochester.edu/~nelson/courses/csc_173/grammars/cfg.html](https://www.cs.rochester.edu/~nelson/courses/csc_173/grammars/cfg.html)

```
<string> --> A | B | ... | Z | a | b | ... | z | 0 | 1 | ... | 9
<year> --> 1 | 2 | ... | 9999
<month> --> 1 | 2 | ... | 12
<day> --> 1 | 2 | ... | 31
<date> --> { year: <year>, month: <month>, day: <day> }

<url> --> http(?s)://<string>
<event> --> {imageurl: <url>, title: <string>, subtitle: <string>, description: <string>, start: <date> (?,end:<date>)}
<experience> --> {title: <string>, events: [<event*>]}
coba
```




