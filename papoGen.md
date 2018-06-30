This theme is going to use *papoGen.css* as UI theme to build some useful template. You can refer to our repository *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* to have more detail.

---
## About *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* in *papoGen*

Different from other themes, *papoGen.css* has defined lots of *attributes* (e.g., *types*, *variations*, etc.) in each component. For simply using, we use a key called `attr` under each `content` to support our *attributes* aforementioned. Notice that even you don't want to use any *attributes* we supported, you also need to add a key `attr` and defined it as an empty object, like `attr: {}`.

```json
{
    "title": "TITLE",
    "content": [{
        "type": "TYPE",
        "attr": {
            "//": "Attributes are used here!",
            "//": "To know how to use each attribute, please follow our definition."
        },
        "data": [{
            "//": "Content shows here!",
            "//": "To know how to show the content in each component, please follow our definition."
        }]
    }]
}
```

Notice that we haven't every kind of *attributes* defined in *papoGen.css*, but we will soon support all of them. To know the *attributes* we currently supported, please refer the following content.

Currently, we **only support the following components** from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*.

* **Components** - Each component are defined in `lib/template/papogen/components/`.
    * *[Elements](https://github.com/toolbuddy/papoGen/wiki/papoGen-Elements)*
        * *[Divider](https://github.com/toolbuddy/papoGen/wiki/papoGen-divider)* - A *divider* is used to separate the content into two parts
        * *[Header](https://github.com/toolbuddy/papoGen/wiki/papoGen-header)* - A *header* is used to show the topic of the following content
        * *[Icon](https://github.com/toolbuddy/papoGen/wiki/papoGen-icon)* - An *icon* is used to indicate the meaning of some concepts
        * *[Image](https://github.com/toolbuddy/papoGen/wiki/papoGen-image)* - An *image* is used to show the figure
        * *[List](https://github.com/toolbuddy/papoGen/wiki/papoGen-list)* - A *list* is used to show the content by the list
        * *[Section](https://github.com/toolbuddy/papoGen/wiki/papoGen-section)* - A *section* is used to display the content in a block
    * *[Displays](https://github.com/toolbuddy/papoGen/wiki/papoGen-Displays)*
        * *[Alert](https://github.com/toolbuddy/papoGen/wiki/papoGen-Alert)* - An *alert* is used to show some notes of near content
        * *[Table](https://github.com/toolbuddy/papoGen/wiki/papoGen-Table)* - A *table* is used to show content in a table format
        * *[Timeline](https://github.com/toolbuddy/papoGen/wiki/papoGen-Timeline)* - A *timeline* is used to show the time-ordered content
        * *[Statistic](https://github.com/toolbuddy/papoGen/wiki/papoGen-Statistic)* - A *statistic* is used to display the content in a simply way