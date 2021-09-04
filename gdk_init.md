
## `gdk_init(scid)` [REQUIRED]

<br>

> ### **Description:**

Must be called before any other GDK extension function, recommend using a Controller persistent object that is created or placed in the first room and this call is in the create event.

<br>

> ### **Parameters:**

|    type    | name     | description                   |
| :--------: | -------- | ----------------------------- |
| *`string`* | **scid** | The Service Configuration ID. |

<br>

> ### **Code Sample:**
  
```gml
gdk_init("00000000-0000-0000-0000-000060ddb039");
```
---
<br>