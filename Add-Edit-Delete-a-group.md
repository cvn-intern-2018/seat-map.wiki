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
![Screen](https://sv1.uphinhnhanh.com/images/2018/07/27/Capture.png)
## <a name="summary">Summary</a>
Admin can add, edit or delete the name and members of a group by clicking on the "Groups" link
> Item descriptions <a name="itemdescriptions"></a>
* Item-1: "Groups" link.
* Item-2: An area to add a new group.
* Item-3: "Group name" label.
* Item-4: A button to delete a group.
* Item-5: A button change the name of the group.
* Item-6: An area to display all groups.
* Item-7: An area to display all members of a group.
* Item-8: A button to remove users.
* Item-9: A button to add users.
* Item-10: Search tool.
* Item-11: An area to display members not belonging to the chosen group.
* Item-12: A button to discard changes.
* Item-13: A button to save changes.
> <a name="operations">Operations</a>
* Item-1: 
  * When you hover the mouse pointer over it, the link changes to orange.
  * When you click on it, the link changes to orange.
* Item-2:
  * Include a text field and a button.
  * Steps to create a new group:
    * Enter a name in the text field.
    * Rules of the name.
      * Contain at least one letter.
      * Do not contain special characters.
    * Click on the button on the right.
    * The new group will be inserted on top of the list.
  * When you hover the mouse pointer over the button
    * The color background changes.
    * The size increases.
* Item-3:
  * Display the name of a group.
  * When you click on it
    * The background color changes to green
    * All members of the group will be displayed on Item-7.
* Item-4: 
  * When you hover the mouse pointer over it
    * The color background changes.
    * The size increases. 
  * When you click on it, a message should appear to confirm your action.

 ![Confirmation](https://upanhtocdo.com/images/2018/07/27/Capture.png)
* Item-5: 
  * When you hover the mouse pointer over it
    * The color background changes.
    * The size increases.
  * When you click on it
    * A pop-up will be displayed for you to enter a new name.
 
    ![Confirmation](https://upanhtocdo.com/images/2018/07/27/Capture4ab18a693fc49772.png)
    * A warning message will be displayed in case the name does not follow the rules or is the same with another one.

    ![Confirmation](https://upanhtocdo.com/images/2018/07/27/Capture8631324a796893d2.png)

     ![Confirmation](https://upanhtocdo.com/images/2018/07/27/Capture6a5b53885faf479f.png)

  * Rules of the name
    * Contain at least one letter.
    * Do not contain special characters.
* Item-6: When there are too many items, there will be a scroll bar to help you scroll up and down.
* Item-7: When there are too many items, there will be a scroll bar to help you scroll up and down.
* Item-8: 
  * When you hover the mouse pointer over it, the background color changes to red.
  * Disabled if there are no members displayed on Item-7.
  * When you click on it, members displayed and chosen on Item-7 will be transferred into Item-11.
* Item-9:
  * When you hover the mouse pointer over it, the background color changes to red.
  * Disabled if there are no members displayed on Item-11.
  * When you click on it, members displayed and chosen on Item-11 will be transferred into Item-7.
  * A message should be displayed to confirm your action in case there are any members belonging to other groups.
* Item-10: You can type any keywords to filter the list displayed on Item-11.
* Item-11:
  * The initial list includes all the members not belonging to the chosen group.   
  * When there are too many items, there will be a scroll bar to help you scroll up and down.
* Item-12: When you click on it, all the changes you have made on Item-7 will be discarded.
* Item-13: When you click on it, all the changes you have made on Item-7 will be saved.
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
    <tr>
      <td>Add</td>
      <td>user_group_name</td>
      <td>string</td>
      <td>name of a group</td>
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