## Custom Context Menu
---
By right-clicking on a reference field, you can open the custom Reference Selector menu.<br>
It supports not only standard reference fields, but also array and list fields.

![img](../images/context_menu1.png)

## Suggestions
---
Suggests objects from the selection history whose names resemble the name of the right-clicked field, best match first (up to 10).<br>
For example, `weaponSocket` suggests **WeaponSocket**, `muzzlePoint` suggests **Muzzle**, and `patrolPoints` suggests **Point_01**.<br>
Prefixes such as `m_` and `_` are ignored, and array elements use the array field's name.<br>
Only objects assignable to the field are listed. If there are no candidates, the menu is grayed out.

![img](../images/context_menu_suggestions.png)

## Selection History 
---
You can assign any object from the selection history as a reference.<br>
Only objects whose types are assignable to the target reference field are displayed.<br>
A component of a different type can also be assigned through its GameObject (e.g. a Camera into a Transform field).

![img](../images/context_menu2.jpg)

## Hierarchy Tree
---
Searches for and assigns objects of the same type as the target reference field from parent, child, and sibling objects in the hierarchy.<br>
When multiple objects are selected, the process is performed individually for each object.<br>
For non-active objects, the search is also performed based on their respective positions in the hierarchy.<br>
If no matching object is found, the reference is set to null.

![img](../images/context_menu3.jpg)

## Copy from Sibling / Copy to Sibling
---
Walks up or down through the siblings (objects under the same parent) in the Hierarchy and copies the field's value with the first one that has the same component. Siblings without the component are skipped.<br>
Example: with A, B (no component), and C in that order and A selected, `Below` targets C.

- `Copy from Sibling`: Copies the sibling's value into the selected object.
- `Copy to Sibling`: Copies the selected object's value into the sibling.
- `Above` / `Below`: Searches above / below the selected object. The name of the sibling found is shown in the menu.
- `(whole array)`: Copies the entire array or list instead of a single element.

When multiple objects are selected, the process is performed individually for each object.

![img](../images/context_menu_sibling.png)

## Get Component
---
Executes operations equivalent to the GetComponent family of APIs directly within the editor.<br>
Supports array fields, and when multiple objects are selected, the process is performed individually for each object.

![img](../images/context_menu5.png)

## Recently Selected
---
Automatically assigns the most recently assignable reference object from the Selection History.

## Last Assigned
---
Reassigns the reference object that was most recently assigned via the Reference Selector menu.

