* [Specification](#specification)
  * [Add/Edit/Delete a user](#aed)
  * [Summary](#summary)
    * [Item descriptions](#itemdescriptions)
    * [Operations](#operations)
* [Internal specification](#internalspecification)
  * [Scheme, data](#schemedata)
  * [Parameters of request](#parametersofrequest)
    * [List](#list) 
# <a name="specification">Specification</a>
## <a name="aed">Add/Edit/Delete a user</a>
![Add/Edit info](http://sv1.upsieutoc.com/2018/07/26/Capture829cbc8cdaacb372.png)
## <a name="summary">Summary</a>
Admin can add a new user, delete or change information of existing users by clicking on the "Users" link
> <a name="itemdescriptions">Item descriptions</a>
* Item-1: "Users" link
* Item-2: Add a new user
* Item-3: Delete the current user
* Item-4: "Name" label
* Item-5: Display all users
* Item-6: Display an avatar
* Item-7: Change the current avatar
* Item-8: Delete the current avatar
* Item-9: Display personal information of the user
* Item-10: Reset all information
* Item-11: Save changes
* Item-12: Unsave changes
> <a name="operations">Operations</a>
* Item-1: When you hover the mouse pointer over it, the link changes to red
* Item-2:
  * When you hover the mouse pointer over the button on the right, its background color changes to red
  * enter a name(at least one letter) in the text field, then click on the button to add a new user 
* Item-3:
  * When you hover the mouse pointer over it, the background color changes to red
  * you can not delete an admin
  * a message should be displayed to confirm your action
* Item-4:
  * Display the name of a user
  * When you click on it
    * the background color changes to green
    * the information and avatar of the user will be display on Item-8 and Item-9, respectively
* Item-5:
  * Administrators will come first, then members
  * When there are too many items, there will be a scroll bar to help you scroll up and down
* Item-7:
  * When you hover the mouse pointer over it, the background color changes to red
  * when you click on it, a file dialog should be displayed for you to choose an image
  * the avatar will not change if the image is too small
* Item-8:
  * When you hover the mouse pointer over it, the background color changes to red
  * disabled if there is no avatar
  * when you click on it, a message should be displayed to confirm your action
* Item-9:
  * allow you to change the information of the fields after clicking on it
  * invalid input: contain special characters
  * email format: ex: john@gmail.com




# <a name="internalspecification">Internal specification</a>
## <a name="schemedata">Schema, data</a>
### Schema
> "users" table
<table>
    <tr>
        <th>field</th>
        <th>id</th>
        <th>name</th>
        <th>password</th>
        <th>group_id</th>
        <th>email</th>
        <th>permission</th>
    </tr>
    <tr>
        <th>Restriction</th>
        <th>int(11), NOT NULL</th>
        <th>varchar(100), COLLATE utf32_vietnamese_ci, DEFAULT NULL</th>
        <th>varchar(255), COLLATE utf32_vietnamese_ci, NOT NULL</th>
        <th>int(11), DEFAULT '1'</th>
        <th>varchar(100), COLLATE utf32_vietnamese_ci, DEFAULT NULL</th>
        <th>int(11), NOT NULL, DEFAULT '0'</th>
    </tr>
  </table>
  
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
    <th>Update users SET name = user_name WHERE id = user_id</th>
  </table>  
## <a name="parametersofrequest">Parameters of request</a>
> <a name="list">List</a>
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
  </table>
  
# Checklist
## Save information of a user
* Success
  * valid input
  * match the requested email format
* Fail
  * Contain special characters
  * Try to make a SQL injection attack 