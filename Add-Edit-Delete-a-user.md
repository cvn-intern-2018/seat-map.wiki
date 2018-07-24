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
![Add/Edit info](https://sv1.uphinhnhanh.com/images/2018/07/24/Captureef9bd.png)
## <a name="summary">Summary</a>
Admin can add a new user, change information of existing users by clicking on the "Users" link
> <a name="itemdescriptions">Item descriptions</a>
* Item-1: "Users" link
* Item-2: Change the current avatar
* Item-3: Delete the current avatar
* Item-4: Display personal information of the user
* Item-5: Unsave changes
* Item-6: Reset all information
* Item-7: Save changes
* Item-8: Add a new user
* Item-9: Display all users
* Item-10: Delete the current user 
* Item-11: "Name" label
* Item-12: Display an avatar
> <a name="operations">Operations</a>
* Item-9:
  * Administrators will come first, then members
  * When there are too many items, there will be a scroll bar to help you scroll up and down
* Item-10: you can not delete an admin
# <a name="internalspecification">Internal specification</a>
## <a name="schemedata">Scheme, data</a>
> Operations on table "users"
* Delete <table>
    <th>DELETE FROM users WHERE id = user_id</th>
  </table>
* Add <table>
    <th> INSERT INTO users (name, id)
         VALUES ("NEW USER")</th>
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
      <td>Delete</td>
      <td>user_id</td>
      <td>string</td>
      <td>id of a user</td>
    </tr>
    <tr>
      <td>Update</td>
      <td>user_name</td>
      <td>string</td>
      <td>name of a user</td>
    </tr>
  </table>