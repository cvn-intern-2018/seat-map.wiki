* [Specification](#specification)
  * [Add/Edit/Delete a user](#aed)
  * [Summary](#summary)
    * [Item descriptions](#itemdescriptions)
    * [Operations](#operations)
* [Internal specification](#internalspecification)
  * [Schema, data](#schemedata)
  * [Parameters of request](#parametersofrequest)
    * [List](#list) 
# <a name="specification">Specification</a>
## <a name="aed">Add/Edit/Delete a user</a>
![Add/Edit info](http://sv1.upsieutoc.com/2018/07/27/Capture645830fb2bae7705.png)
## <a name="summary">Summary</a>
Admin can add a new user, delete or change information of existing users by clicking on the "Users" link.
> <a name="itemdescriptions">Item descriptions</a>
* Item-1: "Users" link.
* Item-2: An area to add a new user.
* Item-3: A button to delete the corresponding user.
* Item-4: A label.
* Item-5: An area to display all users.
* Item-6: An area to display an avatar.
* Item-7: A button to change the avatar.
* Item-8: A button to delete the current avatar.
* Item-9: An area to display personal information of the user.
* Item-10: A button to reset all information.
* Item-11: A button to save changes.
* Item-12: A button to discard changes.
> <a name="operations">Operations</a>
* Item-1: 
  * When you hover the mouse pointer over it, the link changes to orange.
  * When you click on it, the link changes to orange.
* Item-2:
  * When you hover the mouse pointer over the button on the right, its background color changes to red.
  * You should enter a name(at least one letter) in the text field, then click on the button to add a new user. 
* Item-3:
  * When you hover the mouse pointer over it, the background color changes to red.
  * You can not delete an admin.
  * A message should be displayed to confirm your action.
* Item-4:
  * Display the name of a user.
  * When you click on it
    * The background color changes to green.
    * The information and avatar of the user will be displayed on Item-8 and Item-9, respectively.
* Item-5:
  * Administrators will come first, then members.
  * When there are too many items, there will be a scroll bar to help you scroll up and down.
* Item-7:
  * When you hover the mouse pointer over it, the background color changes to red.
  * when you click on it, a file dialog should be displayed for you to choose an image.
  * The avatar will not change if the image is too small.
* Item-8:
  * When you hover the mouse pointer over it, the background color changes to red.
  * Disabled if there is no avatar.
  * When you click on it, a message should be displayed to confirm your action.
* Item-9:
  * Allow you to change the information of the fields after clicking on it.
  * The initial value of all the fields(Except "full name") is empty.
  * The field "Full name" must contain at least one letter.
  * Invalid input: contain special characters.
  * Requested email format: ex: john@gmail.com.
* Item-10: When you click on it, it will bring all the fields displayed on Item-9 to the initial state.
* Item-11: 
  * When you click on it
    * It will save all the changes you have made on Item-9.
    * In case you do not follow the rules, a warning message should be displayed. 
* Item-12: When you click on it, it will discard all the changes you have made on Item-9.
# <a name="internalspecification">Internal specification</a>
## <a name="schemedata">Schema, data</a>
### Schema
> "users" table
  * [Click here](https://github.com/cvn-intern-2018/seat-map/wiki/Database) for more information.
  
### Data
> Operations on table "users"
* Delete <table>
    <th>DELETE FROM users WHERE id = user_id</th>
  </table>
* Add <table>
    <th> INSERT INTO users (name)
         VALUES (user_name)</th>
  </table> 
* Update <table>
    <th>Update users SET name = user_name, phone = user_phonenumber, email = email, user_group_id = group_id WHERE id = user_id</th>
  </table>  
## <a name="parametersofrequest">Parameters of request</a>
> <a name="list">List</a>
* POST /users/save/
  <table>
    <th>Change type</th>
    <th>Parameters</th>
    <th>Value</th>
    <th>Note</th>
    <tr>
      <td>Add</td>
      <td>user_id</td>
      <td>string</td>
      <td>id of a user</td>
    </tr>
    <tr>
      <td>Add</td>
      <td>user_name</td>
      <td>string</td>
      <td>name of a user</td>
    </tr>
    <tr>
      <td>Add</td>
      <td>user_phone</td>
      <td>string</td>
      <td>name of a user</td>
    </tr>
    <tr>
       <td>Add</td>
       <td>user_email</td>
       <td>string</td>
       <td>name of a user</td>
    </tr>
    <tr>
       <td>Add</td>
       <td>user_group_id</td>
       <td>string</td>
       <td>name of a user</td>
    </tr>
  </table>
  
# Checklist
## Save information of a user
* Success
  * Match the requested email format.
  * The field "Full name" contain at least one letter.
* Fail
  * Contain special characters.
  * Try to make a SQL injection attack.
## Delete a user
* Success
  * The action has been confirmed before.
* Fail
  * Delete an admin.
  * The action has not been confirmed before.   