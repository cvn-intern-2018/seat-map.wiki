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
> "user_group" table
  * [Click here](https://github.com/cvn-intern-2018/seat-map/wiki/Database) for more information.  
### Data
> Operations on "user_group" table
* Delete <table>
    <th>DELETE FROM user_group WHERE id = user_group_id</th>
  </table>
* Add <table>
    <th> INSERT INTO user_group (name)
         VALUES (user_group_name)</th>
  </table> 
* Update <table>
    <th>Update user_group SET name = user_group_name WHERE id = user_group_id</th>
  </table>  
##  <a name="parametersofrequest">Parameters of request</a>
> <a name="list">List</a>
  * POST /group/save/
  <table>
    <th>Change type</th>
    <th>Parameters</th>
    <th>Value</th>
    <th>Note</th>
    <tr>
      <td>Add</td>
      <td>user_group_id</td>
      <td>string</td>
      <td>id of a group</td>
    </tr>
  </table>
  
# Checklist
## Change the name of groups
* Success
  * Contain at least one letter.
* Fail
  * Leave the input blank.
  * Contain special characters.
  * The same name with another group.
  * Try to make a SQL injection attack.
## Add users to a group
* Success
  * The users do not belong to any groups.
  * You confirm the action in case there are any users belonging to other groups.
* Fail
  *  You do not confirm your action in case there are any users belonging to other groups.
## Delete a group
* Success
  * The action has been confirmed before.
* Fail
  * The action has not been confirmed before.
