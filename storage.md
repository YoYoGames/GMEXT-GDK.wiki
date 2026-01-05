<a id="top"></a>

# **Storage Module**

The Storage Module provides the developer with functions to save and load data associated with a given user.

## Storage Functions

The following functions are provided for working with user data storage:

* [gdk_load_buffer](storage#gdk_load_buffer)
* [gdk_save_buffer](storage#gdk_save_buffer)
* [gdk_save_group_begin](storage#gdk_save_group_begin)
* [gdk_save_group_end](storage#gdk_save_group_end)
* [xboxone_get_savedata_user](storage#xboxone_get_savedata_user)
* [xboxone_set_savedata_user](storage#xboxone_set_savedata_user)
* [xboxone_set_savedata_uwp_compatibility](storage#xboxone_set_savedata_uwp_compatibility)

## Note on cross-platform saves

The Xbox runner will always insert saves inside a "root" folder at the top level, so if you need to find those saves with the GDK runner, you need to prepend save locations with "root/", e.g. if you saved "saves/save1.sav" on Xbox, you will find that file at "root/saves/save1.sav" on GDK Windows.

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_load_buffer

This function is used to load data from a file that you previously saved using the [gdk_save_buffer](storage#gdk_save_buffer) function. The data from the file is loaded into a buffer that you need to have created previously.
The `offset` defines the starting position within the buffer for loading (in bytes), and the `size` is the size of the buffer area to be loaded from that offset onwards (also in bytes). You can supply a value of -1 for the `size` argument and the entire buffer will be loaded.
Note that the function will load from a "default" folder, which does not need to be included as part of the file path you provide. This folder will be created if it doesn't exist when you save a file using [gdk_save_buffer](storage#gdk_save_buffer).

> [!IMPORTANT]
>
>  Before using this function it's required to set the workspace for storage operations using the function [xboxone_set_savedata_user](storage#xboxone_set_savedata_user).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm).

<br>

**Syntax:**

> ```gml
> gdk_load_buffer(buffer_idx, filename, offset, size)
> ```

|Argument|Type|Description|
|----|----|----|
|buffer_idx|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the buffer to load data into|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to load|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset within the buffer to load from (in bytes)|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the buffer area to load (in bytes)|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 if there was an error, otherwise the task request ID)

<br>

**Triggers:**

> [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm)

|Key|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identifier of the asynchronous request|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value if there has been an error (error code)|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|1 if successful, 0 if failed|
|file_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total size of the file being loaded|
|load_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes loaded into the buffer|

<br>

**Example:**

```gml
requestId = gdk_load_buffer(buff, "player_save.sav", 0, 16384);
```
In the code above we load a file into a buffer (`buff`). The function call will then return a request ID (`requestId`) that can be used inside an [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm) event.
```gml
if (async_load[? "id"] == requestId)
  {
      if (async_load[? "status"] == false)
      {
          show_debug_message("Load failed!");
      }
      else
      {
          show_debug_message("Load succeeded!");
      }
  }
```
The code above matches the response against the correct request **id**, providing a success message if **status** is true.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_save_buffer

With this function you can save a buffer (or a part of it) to a file, ready to be read back into memory using the [gdk_load_buffer](storage#gdk_load_buffer) function. The `offset` defines the start position within the buffer to start saving from (in bytes), and the `size` is the size of the buffer area to be saved from that offset onwards (also in bytes).

[[Important: Before using this function it's required to set the workspace for storage operations using the function [xboxone_set_savedata_user](storage#xboxone_set_savedata_user).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm).

<br>

**Syntax:**

> ```gml
> gdk_save_buffer(buffer_idx, filename, offset, size)
> ```

|Argument|Type|Description|
|----|----|----|
|buffer_idx|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the buffer to save|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The place where to save the buffer to (path + filename + extension)|
|offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The start position within the buffer for saving (in bytes)|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the buffer area to be saved (in bytes)|

<br>

 <br>

<br>

**Returns:**

> [Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

real (-1 if there was an error, otherwise the task request ID)

<br>

**Triggers:**

> [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm)

|Key|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identifier of the asynchronous request|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value if there has been an error (error code)|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|1 if successful, 0 if failed|

<br>

**Example:**

```gml
requestId = gdk_save_buffer(buff, "player_save.sav", 0, 16384);
```
In the code above we save a buffer (`buff`) into a file. The function call will then return a request ID (`requestId`) that can be used inside an [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm) event.
```gml
if (async_load[? "id"] == requestId)
{
    if (async_load[? "status"] == false)
    {
        show_debug_message("Save failed!");
    }
    else
    {
        show_debug_message("Save succeeded!");
    }
}
```
The code above matches the response against the correct request **id**, providing a success message if **status** is true.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_save_group_begin

This function is called when you want to begin the saving of multiple buffers to multiple files. The `container_name` is a string and will be used as the directory name for where the files will be saved, and should be used as part of the file path when loading the files back into the IDE later (using the [gdk_load_buffer](storage#gdk_load_buffer) function). This function is only for use with the [gdk_save_buffer](storage#gdk_save_buffer) function and you must also end the group save by calling [gdk_save_group_end](storage#gdk_save_group_end) function, otherwise the files will not be saved out.

<br>

**Syntax:**

> ```gml
> gdk_save_group_begin(container_name)
> ```

|Argument|Type|Description|
|----|----|----|
|container_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the container|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
gdk_save_group_begin("SaveGame");
save1 = gdk_save_buffer(buff1, "player_save1.sav", 0, 16384);
save2 = gdk_save_buffer(buff2, "player_save2.sav", 0, 16384);
save3 = gdk_save_buffer(buff3, "player_save3.sav", 0, 16384);
save4 = gdk_save_buffer(buff4, "player_save4.sav", 0, 16384);
gdk_save_group_end();
```
In the code above we save multiple buffers into different files using a buffer group for them. All the files will be saved inside the same `"SaveGame"` folder.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_save_group_end

This function finishes the definition of a buffer save group. You must have previously called the function [gdk_save_group_begin](storage#gdk_save_group_begin) to initiate the group, then call the function [gdk_save_buffer](storage#gdk_save_buffer) for each file that you wish to save out. Finally you call this function, which will start the saving of the files.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm).

<br>

**Syntax:**

> ```gml
> gdk_save_group_end()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(-1 if there was an error, otherwise the task request ID)

<br>

**Triggers:**

> [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm)

|Key|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique identifier of the asynchronous request|
|error|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|0 if successful, some other value if there has been an error (error code)|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|1 if successful, 0 if failed|

<br>

**Example:**

```gml
gdk_save_group_begin("SaveGame");
gdk_save_buffer(buff1, "player_save1.sav", 0, 16384);
gdk_save_buffer(buff2, "player_save2.sav", 0, 16384);
gdk_save_buffer(buff3, "player_save3.sav", 0, 16384);
gdk_save_buffer(buff4, "player_save4.sav", 0, 16384);
requestId = gdk_save_group_end();
```
In the code above we save multiple buffers into different files using a buffer group for them. All the files will be saved inside the same `"SaveGame"` folder. Afterwards we end the group with a `gdk_save_group_end()` call, which will then return a request ID (`requestId`) that can be used inside an [Save/Load Async Event](https://manual.gamemaker.io/lts/en/The_Asset_Editors/Object_Properties/Async_Events/Save_Load.htm).

```gml
if (async_load[? "id"] == requestId)
{
    if (async_load[? "status"] == false)
    {
        show_debug_message("Group save failed!");
    }
    else
    {
        show_debug_message("Group save succeeded!");
    }
}
```
The code above matches the response against the correct request **id** , providing a success message if **status** is true.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_get_savedata_user

This function returns the user ID pointer (or the constant `pointer_null`) currently associated with file saving. See [xboxone_set_savedata_user](storage#xboxone_set_savedata_user) for further details.

<br>

**Syntax:**

> ```gml
> xboxone_get_savedata_user()
> ```

<br>

 <br>

<br>

**Returns:**

> [Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

(The user ID currently being used for save data)

<br>

**Example:**

```gml
if (xboxone_get_savedata_user() != user_id[0])
{
    xboxone_set_savedata_user(user_id[0]);
}
```
In the code above we check to see if the current savedata user is set to the user in the index 0 of the `user_id` array, and if not, we set it to that user id.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_set_savedata_user

This function sets all future file operations operating in the save game area (i.e. all file reads and writes made using the [gdk_load_buffer](storage#gdk_load_buffer) and [gdk_save_buffer](storage#gdk_save_buffer) functions) to be associated with the specified user. This can be called as often as necessary to redirect save data to the appropriate user, or you can use the constant `pointer_null` to lock save/load features.

<br>

**Syntax:**

> ```gml
> xboxone_set_savedata_user(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[Pointer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user ID pointer|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (xboxone_get_savedata_user() != user_id[0])
{
    xboxone_set_savedata_user(user_id[0]);
}
```
In the code above we check to see if the current savedata user is set to the user in the index 0 of the `user_id` array, and if not, we set it to that user id.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# xboxone_set_savedata_uwp_compatibility

*Added in GameMaker 2023.6*

This function enables compatibility with old UWP save files, as GDK uses a different path format from UWP. Enabling this will make the runner use the same paths as the old UWP runner, making your GDK builds compatible with save files made with the UWP runner.

This should be called before the game performs any savedata related file operations.

This is **only** intended to be used for projects that are updating an already-released UWP title to use GDK instead. It is not meant for use with new projects.

<br>

**Syntax:**

> ```gml
> xboxone_set_savedata_uwp_compatibility()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>