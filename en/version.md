# Version
---
## 2.2.1
- [Context Menu] [Bugfix] Fixed `Copy from Sibling` / `Copy to Sibling` sometimes copying between selected objects instead of with the sibling shown in the menu when multiple objects were selected.
- [Context Menu] [Bugfix] Fixed `Copy to Sibling` not skipping siblings that lack the target field (e.g. a list element), which could copy to a different object than the one shown in the menu.

## 2.2.0 (2026-11-28)
- [Context Menu] Added a `Suggestions` menu that lists objects from the selection history whose names resemble the right-clicked field name, best match first (e.g. weaponSocket → WeaponSocket).
- [Context Menu] Renamed `Nearest Sibling` to `Copy from Sibling` / `Copy to Sibling`, and Prev/Next items to Above/Below, so the copy direction and target are clear.
- [Context Menu] References can now be assigned from a component of a different type via its GameObject (e.g. a Camera into a Transform field).
- [Context Menu] [Bugfix] Fixed Hierarchy Tree assigning the wrong object when used on an object that is not at the scene root.
- [Preferences] Restoring the selection after opening a folder now temporarily locks the Inspector instead.

## 2.1.0 (2026-03-16)
- [Selection History] Objects assigned as references are now automatically added to the Selection History, allowing quick re-access even if they were not directly selected.
- [Preferences] Added an option to automatically restore the previously selected object when opening a folder. This helps prevent the Inspector from unexpectedly switching to a folder view, reducing workflow interruptions.
- [Preferences] Migrated settings previously stored in EditorPrefs to a ScriptableObject-based system.
- [Preferences] Fixed an issue where some options were not visible in the Preferences window.

## 2.0.0 (2026-01-31)
- Refactoring resulted in slight performance improvements.
- Updated all documentation and logo images.
- [Context Menu] Added a GetComponent action to the context menu.
- [Context Menu] Added Sibling actions to the context menu.
- [Context Menu] Updated the Hierarchy Tree action so that, when used during multi-object editing, references are searched within each selected object’s own hierarchy tree.
- [Inspector Menu] Changed the default shortcuts for Prev/Next actions to Shift + Mouse Wheel Down/Up.
- [Inspector Menu] Updated the appearance of Open History feature.
- [Inspector Menu] Added an option to open the Properties editor window by Ctrl + Click when selecting an item in Open History.
- [Inspector Menu] Added "Edit Preferences", "Editor Shortcuts", and "Version" to the right-side configuration button menu.
- [Preferences] Added a dedicated Reference Selector section.
- [Preferences] Added a maximum selection history count option.

## 1.0.2 (2025-06-26)
- [Bugfix] Opening the context menu for a field in a specific generic class causes an exception.

## 1.0.1 (2025-06-12)
- [Bugfix] There are specific cases where components with namespaces under UnityEngine cannot be retrieved.

## 1.0.0 (2025-02-13)
- First release
