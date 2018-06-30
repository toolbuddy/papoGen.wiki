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

---
## Elements

Currently, we **only support the following attributes** of each *element* from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*. We will soon support all of them from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*. You can refer to our [wiki](https://github.com/toolbuddy/papoGen.css/wiki)* to have more detail.

### Divider

* **Types**: `type: "divider"`
* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
    |---|---|---|---|
    | Cleared | `cleared` | BOOLEAN | `true` / `false`| 
    | Compact | `compact` | BOOLEAN | `true` / `false`|
    | Inverted | `inverted` | BOOLEAN | `true` / `false`|
    | Section | `section` | BOOLEAN | `true` / `false`|

* **Data** (Defined under key `data`)

    | Data | Key | Type of Value | Value |
    |---|---|---|---|
    | Divider Content | None | STRING | String |

### Header

* **Types**: `type: "header"`
* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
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

    | Data | Key | Type of Value | Value |
    |---|---|---|---|
    | Header Content | none | STRING | String |

### Icon

* **Types**: `type: "icon"`
* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
    |---|---|---|---|
    | Circular | `circular` | BOOLEAN | `true` / `false` |
    | Color | `color` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Inverted | `inverted` | BOOLEAN | `true` / `false` |
    | Size | `size` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Squared | `squared` | BOOLEAN | `true` / `false` |

### Image

* **Types**: `type: "image"`
* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
    |---|---|---|---|
    | Avatar | `avatar` | BOOLEAN | `true` / `false` |
    | Centered | `centered` | BOOLEAN | `true` / `false` |
    | Floated | `floated` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Fluid | `fluid` | BOOLEAN | `true` / `false` |
    | Inline | `inline` | BOOLEAN | `true` / `false` |
    | Rounded | ``rounded | BOOLEAN | `true` / `false` |
    | Size | `size` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |

* **Data**

    | Data | Key | Type of Value | Value |
    |---|---|---|---|
    | Image URL | `url` | STRING | URL |

### List

* **Types**: `type: "list"`
* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
    |---|---|---|---|
    | Bulleted | `bulleted` | BOOLEAN | `true` / `false` |
    | Celled | `celled` | BOOLEAN | `true` / `false` |
    | Divided | `divided` | BOOLEAN | `true` / `false` |
    | Horizontal | `horizontal` | BOOLEAN | `true` / `false` |
    | Inverted | `inverted` | BOOLEAN | `true` / `false` |
    | Ordered | `ordered` | BOOLEAN | `true` / `false` |
    | Relaxed | `relaxed` | BOOLEAN | `true` / `false` |
    | Selectable | `selectable` | BOOLEAN | `true` / `false` |
    | Size | `size` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |

* **Data**

    | Data | Key | Type of Value | Value |
    |---|---|---|---|
    | List Content | `name` | STRING | String |
    | List Detail | `detail` | STRING | String |
    | Nested List | `items` | OBJECT ARRAY | Each object can contain `name`, `detail`, and even `items` |

### Section

* **Types**: `type: "section"`
* **Attributes** (Defined under key `attr`)

    | Attributes | Key | Type of Value | Value |
    |---|---|---|---|
    | Aligned | `aligned` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Basic | `basic` | BOOLEAN | `true` / `false` |
    | Cleared | `cleared` | BOOLEAN | `true` / `false` |
    | Color | `color` | STRING | Defined in *[papoGen.css](https://github.com/toolbuddy/papoGen.css)* |
    | Compact | `compact` | BOOLEAN | `true` / `false` |
    | Floated | `floated` | BOOLEAN | `true` / `false` |
    | Inverted | `inverted` | BOOLEAN | `true` / `false` |
    | Padded | `padded` | BOOLEAN | `true` / `false` |
    | Raised | `raised` | BOOLEAN | `true` / `false` |

* **Data** (Defined under key `data`)

    | Data | Key | Type of Value | Value |
    |---|---|---|---|
    | Section Content | none | STRING | String |

---
## Displays

Currently, we **only support the following attributes** of each *display* from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*. We will soon support all of them from *[papoGen.css](https://github.com/toolbuddy/papoGen.css)*. You can refer to our [wiki](https://github.com/toolbuddy/papoGen.css/wiki)* to have more detail.

