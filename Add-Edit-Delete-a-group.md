* [Specification](#specification)
  * [Add/Edit/Delete a group](#aed)
  * [Summary](#summary)
    * [Item descriptions](#itemdescriptions)
    * [Operations](#operations)
* [Internal specification](#internalspecification)
  * [Schema, data](#schemedata)
  * [Parameters of request](#parametersofrequest)
    * [List](#list)
# <a name="specification">Specification</a>
## <a name="aed">Add/Edit/Delete a group</a>
![Screen](https://imgur.com/iLR6xsr.jpg)
## <a name="summary">Summary</a>
When click on `Groups` menu on header, admin will be redirected to this page.
Admin can add, edit or delete groups so as change the membership of member in group link.
> Item descriptions <a name="itemdescriptions"></a>
* Item-1: Page heading.
* Item-2: Group manage area.
* Item-3: Area label.
* Item-4: Add group button.
* Item-5: Name of selecting group heading.
* Item-6: New group name input field.
* Item-7: Group's member multiple select.
* Item-8: Non-member multiple select.
* Item-9: Add text with left arrow background image.
* Item-10: Group items.
* Item-11: Group name editing button.
* Item-12: Group deleting button.
* Item-13: Remove text with right arrow background image.
* Item-14: Button save all membership changing.
* Item-15: Button discard all membership changing.
* Item-16: Button cancel.

> <a name="operations">Operations</a>
* Item-4: On item-4 clicked:
  * When there's no unsaved membership change.
    * If item-6 has no value, a prompt of browser will appear to remind user to fill the item-6.
    ![Prompt to add group name](https://imgur.com/CAUF0hZ.jpg)
    * If item-6 has a value same as name of a existed group or longer than 100 characters, an error notification will
    appear to anounce about the errors.
    * If item-6 has an available name and short than 100 characters, the name of the group will be changed to new name.
  * When there're some membership changing, a popup will appear to confirm about next action.
    * If admin selects `Close`, the popup will be hidden and and no change need to make.
    * If admin selects `Discard`, all last changing about membership will be discarded and new group will be add
    * If admin selects `Save change`, all changing of membership will be saved and the page will be reloaded.
    ![Popup confirm action](https://imgur.com/U96s7D3.jpg)
* Item-9: On item-9 clicked, selected options in item-8 will be hidden, corresponding options will be shown in item-7.
* Item-10: On one of item in item-10 clicked:
  * If there no changing about membership of last selected group, group item's background color will be changed to gray,
  item-5, item-7 and item-8 will be updated:
    * Item-5: Change to name of group has just been selected.
    * Item-7: All members of selected group will be shown, the rest will be hidden.
    * Item-8: All user which are not member of selected group will be shown, the rest will be hidden.
  * If there are some changing about membership of last selected group, a popup will be shown to ask for user action
    * If admin selects `Close`, the popup will be hidden and and no change need to make.
    * If admin selects `Discard`, all last changing about membership will be discarded and item-5, item-7, item-8 will 
    be update to new selected group like mentioned above.
    * If admin selects `Save change`, all changing of membership will be saved and the page will be reloaded.
* Item-11: When admin clicks on item-11 of a group item, label of that item will be hidden and replaced with a text 
input with value is the current name of that group. Concurrently, item-11 and item-12 of that group item will be change
to `Save` item and `Close` item like below. After changing value of the field:
  * If admin click on `Save` button or lose focus on the field, new name will be validated:
    * If the name is available or same as its old name, the group's name will be changed and item-5 and item-10 of group 
    item will be updated, input field will be hidden so as `Save` and `Close` buttons, the item-10, item-11 and item-12
    of group item will be back.
    * If the name is existed, the value of input field will be changed to old value and a notification will be shown to
    announce about the error. The notification will be disappeared after 5 seconds.
    ![Edit group name with error box](https://imgur.com/3ERPPBB.jpg)
* Item-12: on item-12 clicked:
  * When there's no unsaved membership change, a popup will be shown to confirm about deletion:
    * If admin click on delete button, that group will be deleted.
    * If admin click on cancel button, the popup will be hidden.
  * When there're some unsaved membership change, a popup will be shown to confirm about next action:
    * If admin selects `Close`, the popup will be hidden and and no change need to make.
    * If admin selects `Discard`, all last changing about membership will be discarded and group will be deleted.
    * If admin selects `Save change`, all changing of membership will be saved and the page will be reloaded.

# <a name="internalspecification">Internal specification</a>
## <a name="schemedata">Schema, data</a>
### Schema
> "user_groups" table
  * [Click here](https://github.com/cvn-intern-2018/seat-map/wiki/Database) for more information.

### Data
> Operations on "user_groups" table

* Add 
  | user_groups |
  |---|
  | INSERT INTO user_groups (name) VALUES (user_group_name) |
  
* Update
  | user_groups |
  |---|
  | Update user_groups SET name = user_group_name WHERE id = user_group_id |
  
* Delete
  | user_groups |
  |---|
  | DELETE FROM user_groups WHERE id = user_group_id |

> Operations on "users" table
* Update membership
  | users |
  |---|
  | Update users SET user_group_id = new_user_group_id WHERE user_group_id IN (added_user_ids) |
  | Update users SET user_group_id = unassigned_group_id WHERE user_group_id IN (removed_user_ids) |
  * unassigned_group_id

##  <a name="parametersofrequest">Parameters of request</a>
> <a name="list">List</a>
  * POST /group-setting/new/
  
  | Change type | Parameters | Value | Note |
  |---|---|---|---|
  | Add | user_group_name | string | Name of new group |

  * POST /group-setting/edit/

  | Change type | Parameters | Value | Note |
  |---|---|---|---|
  | Add | user_group_id | int | Id of editing group |
  | Add | user_group_name | string | New name of editing group |

  * POST /group-setting/delete/

  | Change type | Parameters | Value | Note |
  |---|---|---|---|
  | Add | user_group_id | int | Id of deleting group |

  * POST /group-setting/update-user/

  | Change type | Parameters | Value | Note |
  |---|---|---|---|
  | Add | new_user_group_id | int | Id of group user are moved to |
  | Add | added_user_ids | array | Ids of users added to the group |
  | Add | removed_user_ids | array | Ids of users removed from the group |
  
# Checklist
## Add new group
* Success
  * Group's trimmed name contains 1 to 100 characters.
  * Group's trimmed name is different from other groups's name.
* Failure
  * Group's trimmed name doesn't has any characters.
  * Group's trimmed name has more than 100 characters.
  * Group's trimmed name is same as other group's name.
  * Able to perform an XSS attack.

## Change the name of groups
* Success
  * Group's trimmed name contains 1 to 100 characters.
  * Group's trimmed name is different from other groups's name.
* Failure
  * Group's trimmed name doesn't has any characters.
  * Group's trimmed name has more than 100 characters.
  * Group's trimmed name is same as other group's name.
  * Able to perform an XSS attack.
  * Able to perform an SQL injection attack.

## Delete a group
* Success
  * The action has been confirmed before.
* Failure
  * The action has not been confirmed before.
  * Able to perform an SQL injection attack.

## Update membership of a group
* Success
  * The added users are set to new group and removed user are set to unassigned group.
  * Users must not be able to removed from unassigned group.
* Failure
  * You do not confirm your action in case there are any users belonging to other groups.
  * Able to remove users from unassigned group.
  * Able to perform an SQL injection attack.
  