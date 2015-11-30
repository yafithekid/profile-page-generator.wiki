# Grammar

Based on [https://www.cs.rochester.edu/~nelson/courses/csc_173/grammars/cfg.html](https://www.cs.rochester.edu/~nelson/courses/csc_173/grammars/cfg.html)

```
<string> --> A | B | ... | Z | a | b | ... | z | 0 | 1 | ... | 9
<year> --> 1 | 2 | ... | 9999
<month> --> 1 | 2 | ... | 12
<day> --> 1 | 2 | ... | 31
<date> --> { year: <year>, month: <month>, day: <day> }

<url> --> http://<string> | https://<string>
<event> --> {imageurl: <url>, title: <string>, subtitle: <string>, description: <string>, start: <date> (,end:<date>)?}
<experience> --> {title: <string>, events: [<event*>]}
<portfolio> --> {title: <string>, description: <string>, projects: [<project*>]}
<project> --> {title: <string>, category: <string>, subtitle: <string>, description: <string>, thumbnail_url: <url>, image_url: <url>}

<Title> --> {background_image : <url> , tag_line : <string> , sub_tag_line : <string> , button : <string> }
```




