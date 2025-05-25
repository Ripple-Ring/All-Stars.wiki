# Function List

## Squigglepants table

### Gametype functions

#### addGametype(table t)
**Attributes**
These are the attributes a gametype can have, bold ones HAVE to be specified.
- `name`: The gametype's name, used on the level voting screen. Defaults to "Unknown".
- **`identifier`**: Use to generate the constant in which the gametype will be referred to. `identifier = "spongebob"` would result in the `SGT_SPONGEBOB` constant.
- `description`: The gametype's description, TODO: i don't evne know if this will be used :D
- `exclusive`: `true` or `false`, the gametype will only show for maps that support it. Defaults to false. To make your map support a mode see the [Map Support](https://www.youtube.com/watch?v=dQw4w9WgXcQ) page.


#### 2. table (its just here)
| Function          | Return value(s) | Description        |
| ----------------- | --------------- | ------------------ |
| `insert function` | nil             | insert description |
