* [Specification](#specification)
  * [Seat map view](#seatmap-view)
    * [Summary](#summary)
    * [Item descriptions](#item-descriptions)
    * [Operations](#operations)
    * [Permissions](#permissions)
* [Internal specification](#internal)
  * [Schema, data](#schema-data)
    * [Schema](#schema)
      * [Schema - New tables](#new-table)
        * [Operations on this table](#new-table-operations)
        * [Description](#new-table-description)
      * [Schema - Modifying tables](#modify-table)
        * [Description](#modify-table-description)
      * [Schema - Deleting tables](#delete-table)
    * [Data](#data)
  * [Parameters of request](#param)
    * [List](#list)
* [Restriction](#restriction)
# <a name="specification">Specification</a>
## <a name="seat-map-view">Seat map view</a>
![alt text](https://i.imgur.com/Gnjjkln.png "Guest - Homeview")
### <a name="summary">Summary</a>
- Guest users can see the seat map detail.
- Admin user can see the seat map detail, edit or delete this seat map.
### <a name="item-descriptions">Item descriptions</a>
- Item 1: 
    - Name of the seat map.
- Item 2:
    - Seat map box.
    - It includes item 3, item 4 item 5, item 6 and the default map.
- Item 3:
    - Users position on the seat map
    - Each user includes their name and their mini-avatar. 
- Item 4: 
    - Detail information of that user.
    - It includes avatar, name, group, phone and email of that user.
    - It's only shown when that user or itself is on hover.
- Item 5:
    - Vertical scrollbar.
    - It's only shown if the height of that seat map is bigger than the screen. 
- Item 6: 
    - Horizontal scrollbar.
    - It's only shown if the width of that seat map is bigger than the screen. 
- Item 7: 
    - Users filter.
    - The default value is ``All users``.
    - Other values are names of groups.
- Item 8:
    - Remove seat map button.
    - Only admin can see this button.
- Item 9:
    - Edit seat map button.
    - Only admin can see this button.
 ### <a name="operations">Operations</a>
- When item 3 is clicked or on hover:
    - item 4 will be displayed.
- When item 7's value is changed:
    - The seat maps will only display users who are in that group.
- When Item 8 is clicked:
    - A confirmation pop-up will appear and ask the admin user if they truly want to delete that seat map.
![Arrange seat - Delete seat map](https://imgur.com/yS0coT7.jpg)
    - If they choose "Delete", that seat map will be deleted, then the page will redirect to the home view.
- When Item 9 is clicked: 
    - Admin will be redirected to the "Edit seat map" page.

 ### <a name="permissions">Permissions</a>
| Use          | View seat map | Add seat map | Delete seat map  | Edit seat map  |
| :-------------:|:------:|:------------:|:----:|:----:|
| Guest users     | :x: | :x: | :x: |:x:|
| Admin      | :white_check_mark:      | :white_check_mark:      |   :white_check_mark: |:white_check_mark: |


# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
### <a name="schema">Schema</a>
none
#### <a name="new-table-description">Description</a>
none
### Data
none
## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
- GET /seatmap/
  
| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | seatmap_id    | int  | ID of the seat map which users want to view |

# <a name="restriction">Restriction</a>
none
