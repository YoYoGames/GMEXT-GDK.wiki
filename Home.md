<a id="top"></a>

# **Home**

## GDK Extension

Welcome to the GDK Extension manual! Here you can find the full API documentation and guides necessary to get you started with creating Microsoft Store games on Windows (64-bit only).

## Guides

Please refer to these guides for building and setting up your project for use with the GDK Extension and configuring files related to the extension.

* [Building Guide (How to build the extension from source)](building_guide)
* [Quick Start Guide (Project setup, sandboxes & configuration files)](gdk_extension_guides)

## Management

Using the GDK Extension **requires** the developer to manually manage it. The following functions are provided for managing the extension:

* [gdk_init](home#gdk_init)
* [gdk_update](home#gdk_update)
* [gdk_quit](home#gdk_quit)

## Modules

Please look at the following sections for information on the different modules present in this library:

* [Base Module](base)
* [Storage Module](storage)
* [Xbox Live Module](xbox_live)
* [In-App Purchases Module](iap)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_init

This function must be called before any other GDK extension function. It is recommended to use a persistent controller/manager object that is created or placed in the first room and to then call this function in its [Create Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

<br>

**Syntax:**

> ```gml
> gdk_init(scid)
> ```

|Argument|Type|Description|
|----|----|----|
|scid|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The service configuration ID (found under **Game setup** on the Partner Center).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
gdk_init("00000000-0000-0000-0000-000060ddb039");
```
The code above initialises the GDK Extension with the provided **SCID** string. This value can be acquired from your `MicrosoftGame.Config` file (that needs to be placed in the included files) or from the Partner Center.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_update

This should be called each frame while GDK extension is active, recommend using a Controller persistent object that is created or placed in the first room and this call is in the [Step Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

<br>

**Syntax:**

> ```gml
> gdk_update()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
gdk_update();
```
In the code above we are ticking the update logic of the GDK extension, faling to call this function will make the extension stop working.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gdk_quit

This should be called on close down and no GDK extension functions should be called after it, recommend using a Controller (persistent) object that is created or placed in the first room and this call is in its [Destroy Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm).

<br>

**Syntax:**

> ```gml
> gdk_quit()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
gdk_quit();
```
In the code above will terminate the GDK extension and no GDK extension functions should be called after it.

<br>

<br>