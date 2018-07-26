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
![Add/Edit/Delete a group](http://sv1.upsieutoc.com/2018/07/26/Capturebfcc19ddfdb68581.png)
## <a name="summary">Summary</a>
Admin can add, edit or delete the name and members of a group by clicking on the "Groups" link
> Item descriptions <a name="itemdescriptions"></a>
* Item-1: "Groups" link
* Item-2: Add a new group
* Item-3: "Group name" label
* Item-4: Delete a group 
* Item-5: Change the name of the group
* Item-6: Display all groups
* Item-7: Display all members of a group
* Item-8: Remove users
* Item-9: Add users
* Item-10: Search tool
* Item-11: Display members not belonging to the chosen group
> <a name="operations">Operations</a>
* Item-1: When you hover the mouse pointer over it, the link changes to red
* Item-2: 
  * Steps to create a new group:
    * enter a name in the text field
    * rules of the name
      * contain at least one letter
      * do not contain special characters
    * click on the button on the right
    * a message should be displayed to confirm your action
  * When you hover the mouse pointer over the button:
    * the color background changes
    * the size increases
* Item-4: 
  * When you hover the mouse pointer over it:
    * the color background changes
    * the size increases 
  * When you click on it, a message should appear to confirm your action
* Item-5: 
  * When you hover the mouse pointer over it:
    * the color background changes
    * the size increases
  * When you click on it, a message should be displayed to alert if its name is the same with another one
  * rules of the name
    * contain at least one letter
    * do not contain special characters
* Item-6: When there are too many items, there will be a scroll bar to help you scroll up and down
* Item-7: When there are too many items, there will be a scroll bar to help you scroll up and down 
* Item-8: 
  * When you hover the mouse pointer over it, the background color changes to red
  * disabled if there is no members displayed on Item-7
  * When you click on it, members displayed and chosen on Item-7 will be transferred into Item-11
* Item-9:
  * When you hover the mouse pointer over it, the background color changes to red
  * disabled if there is no members displayed on Item-11
  * When you click on it, members displayed and chosen on Item-11 will be transferred into Item-7
  * a message should be displayed to confirm your action in case there are any members belonging to other groups
* Item-10:
  * type any keywords to filter the list displayed on Item-11
* Item-11:
  * The initial list includes all the members not belonging to the chosen group   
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
## User search
* Success
  * valid input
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