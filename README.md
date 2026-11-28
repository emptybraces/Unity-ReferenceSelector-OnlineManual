![img](https://emptybraces.github.io/Unity-ReferenceSelector-OnlineManual/images/logo.jpg)

### [Unity Asset Store](https://assetstore.unity.com/packages/slug/308300)
### [Online Manual](https://emptybraces.github.io/Unity-ReferenceSelector-OnlineManual/)


# Introduction

This asset was created to reduce drag-and-drop actions when assigning reference fields in the Unity Editor.<br>
It provides the following two main features.

## 1. Reference Field Assignment

You can open a context menu on almost any reference field and quickly assign reference objects from the selection history.<br>
The context menu includes the following options:

- `Suggestions`: Suggest objects from the selection history whose names resemble the field name
- `Selection History`: Assign any object from the selection history
- `Hierarchy Tree`: Assign objects from parent-child relationships
- `Copy from Sibling` / `Copy to Sibling`: Copy values to or from the sibling above or below that has the same component
- `Get Component`: Assign references by executing GetComponent-related methods
- `Recently Selected`: Assign recently selected objects that match the target type
- `Last Assigned`: Assign the last object set using this asset

![img](https://emptybraces.github.io/Unity-ReferenceSelector-OnlineManual/images/intro1.png)

## 2. Selection History

The history of selected objects is stored, and an access button is displayed at the top of the Inspector.<br>
You can quickly access objects in the history using a dropdown list or shortcut keys.<br>
Additionally, you can open the Inspector window for a selected object by **Ctrl+clicking** it.

- `Shift + Mouse Wheel Down`: Select the previous object in the selection history.
- `Shift + Mouse Wheel Up`: Select the next object in the selection history.

(Shortcut keys can be customized from the Edit/Shortcuts window.)

![img](https://emptybraces.github.io/Unity-ReferenceSelector-OnlineManual/images/intro2.jpg)

## 3. Support

- Full Undo support.
- Supports Domain Reload (safe to use during script recompilation).
- Supported Unity version: Unity 6 or later.
- Compatible with Odin Inspector.
- Bug reports can be submitted here:
　<https://github.com/emptybraces/Unity-ReferenceSelector-OnlineManual/issues>
