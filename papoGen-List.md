A list is used to show the content by the list

* **Type**: `type: "list"`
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