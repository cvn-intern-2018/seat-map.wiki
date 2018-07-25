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
![Add/Edit/Delete a group](https://sv1.uphinhnhanh.com/images/2018/07/25/Capturea1ecf.png)
## <a name="summary">Summary</a>
Admin can add, edit or delete the name and members of a group by clicking on the "Groups" link
> Item descriptions <a name="itemdescriptions"></a>
* Item-1: "Groups" link
* Item-2: Display all members after clicking on a group
* Item-3: Display members not belonging to the group
* Item-4: Remove users
* Item-5: Add users
* Item-6: Delete a group 
* Item-7: Change the name of the group
* Item-8: Add a new group
* Item-9: "Group name" label
* Item-10: Search tool
* Item-11: Display all groups
> <a name="operations">Operations</a>
* Item-1: When you hover the mouse pointer over it, the link changes to red
* Item-2: When there are too many items, there will be a scroll bar to help you scroll up and down 
* Item-3: 
    * When there are too many items, there will be a scroll bar to help you scroll up and down
    * the result does not include anonymous members   
* Item-4: 
  * When you hover the mouse pointer over it, the background color changes to red
  * disabled if there is no members displayed on Item-2
  * When you click on Item-4, members displayed and chosen on Item-2 will be transferred into Item-3 
* Item-5:
  * When you hover the mouse pointer over it, the background color changes to red
  * disabled if there is no members displayed on Item-3
  * When you click on Item-5, members displayed and chosen on Item-3 will be transferred into Item-2.
* Item-6: 
  * When you hover the mouse pointer over Item-6:
    * the color background changes
    * the size increases 
  * When you click on it, a message should appear to confirm your action
* Item-7: 
  * When you hover the mouse pointer over Item-7:
    * the color background changes
    * the size increases
  * When you click on it, a message should be displayed to alert if its name is the same with another one
* Item-8: 
  * When you click on Item-8:
    * a new group will be created, the initial name is "New group"
    * you can not use functions of Item-4 and Item-5 for the group until you change its name 
  * When you hover the mouse pointer over Item-8:
    * the color background changes
    * the size increases
* Item-10:
  * Search for desired users by typing any keywords
  * the result will be displayed on Item-3
  * Valid input: [a-z, A-Z, 0-9]
* Item-11: 
  * When there are too many items, there will be a scroll bar to help you scroll up and down
# <a name="internalspecification">Internal specification</a>
## <a name="schemedata">Schema, data</a>
### Schema
> "user_group" table
<table>
    <tr>
        <th>field</th>
        <th>name</th>
        <th>id</th>
    </tr>
    <tr>
        <th>Restriction</th>
        <th>varchar(100), COLLATE utf32_vietnamese_ci, NOT NULL</th>
        <th>int(11), NOT NULL</th>
    </tr>
  </table>
  
### Data
> Operations on "user_group" table
* Delete <table>
    <th>DELETE FROM user_group WHERE id = user_group_id</th>
  </table>
* Add <table>
    <th> INSERT INTO user_group (name)
         VALUES ("NEW GROUP")</th>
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
## User search
* Success
  * valid input: [a-z, A-Z, 0-9]
* Fail
  * Contain special characters
  * Try to make a SQL injection attack
  * Try to make a XSS attack
## Change the name of groups
* Success
  * Contain at least one letter
* Fail
  * leave the input blank
  * Contain special characters
  * the same name with another one
  * Try to make a SQL injection attack 