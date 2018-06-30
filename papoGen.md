This theme is going to use *papoGen.css* as UI theme to build some useful template. You can refer to our repository *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* to have more detail.

---
## About *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* in *papoGen*

Different from other themes, *papoGen.css* has defined lots of *attributes* (e.g., *types*, *variations*, etc.) in each component. For simply using, we use a key called `attr` under each `content` to support our *attributes* aforementioned. Notice that even you don't want to use any *attributes* we supported, you also need to add a key `attr` and defined is as empty object, like `attr: {}`.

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
    * *Elements*
        * *Divider* - A *divider* is used to separate the content into two parts
        * *Header* - A *header* is used to show the topic of the following content
        * *Icon* - An *icon* is used to indicate the meaning of some concepts
        * *Image* - An *image* is used to show the figure
        * *List* - A *list* is used to show the content by the list
        * *Section* - A *section* is used to display the content in a block
    * *Displays*
        * *Alert* - An *alert* is used to show some notes of near content
        * *Table* - A *table* is used to show content in a table format
        * *Timeline* - A *timeline* is used to show the time-ordered content
        * *Statistic* - A *statistic* is used to display the content in a simply way

---
## Elements

Currently, we **only support the following attributes** of each *element* from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*. We will soon support all of them from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*.

### Divider

* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
    |---|---|---|---|
    | Cleared | `cleared` | BOOLEAN | `true` / `false`| 
    | Compact | `compact` | BOOLEAN | `true` / `false`|
    | Inverted | `inverted` | BOOLEAN | `true` / `false`|
    | Section | `section` | BOOLEAN | `true` / `false`|

* **Data** (Defined under key `data`)

    | Data | Key | Type of Value |
    |---|---|---|---|
    | Divider Content | None | STRING | String |

### Header

* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value |
    |---|---|---|---|
    | Aligned | `aligned` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Block | `block` | BOOLEAN | `true` / `false` |
    | Color | `color` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Divided | `divided` | BOOLEAN | `true` / false |
    | Floated | `floated` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Icon | `icon` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Image | `img` | STRING | An URL of image |
    | Inverted | `inverted` | BOOLEAN | `true` / `false` |
    | Size | `size` | STRING | `h1` ~ `h6` |
    | Subheader | `sub` | STRING | String |

* **Data** (Defined under key `data`)

    | Data | Key | Type of Value |
    |---|---|---|---|
    | Header Content | none | STRING |

---
## Displays

Currently, we **only support the following attributes** of each *display* from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*.
