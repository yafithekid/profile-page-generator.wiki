# Grammar

Based on [https://www.cs.rochester.edu/~nelson/courses/csc_173/grammars/cfg.html](https://www.cs.rochester.edu/~nelson/courses/csc_173/grammars/cfg.html)

```
<string> --> A | B | ... | Z | a | b | ... | z | 0 | 1 | ... | 9
<year> --> 1 | 2 | ... | 9999
<month> --> 1 | 2 | ... | 12
<day> --> 1 | 2 | ... | 31
<date> --> { year: <year>, month: <month>, day: <day> }
<profile_type> --> facebook | twitter | linkedin

<url> --> http://<string> | https://<string>
<event> --> {imageurl: <url>, title: <string>, subtitle: <string>, description: <string>, start: <date> (,end:<date>)?}
<experience> --> {title: <string>, events: [<event*>]}
<portfolio> --> {title: <string>, description: <string>, projects: [<project*>]}
<project> --> {title: <string>, category: <string>, subtitle: <string>, description: <string>, thumbnail_url: <url>, image_url: <url>}

<profile> --> {profile_type: <profile_type>, profile_username: <string>}
<about> --> {photo: <url>, name: <string>, address: <string>, telp_num: <string>, email: <string>, description: <string>, profiles: [<profile*>]}

<Title> --> {background_image : <url> , tag_line : <string> , sub_tag_line : <string> , button : <string> }
```




