* [Specification](#specification)
  * [Seat map detail](#seat-map-detail)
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
## <a name="seat-map-detail">Seat map detail</a>
![alt text](https://i.imgur.com/TOLM26O.png "Guest - Seat map detail")
### <a name="summary">Summary</a>
- Guest users can see the seat map detail.
- The admin user can see the seat map detail, edit or delete this seat map.
### <a name="item-descriptions">Item descriptions</a>
- Item 1:
    - `Edit seat map` button.
    - Only admin can see this button.
- Item 2:
    - ``Remove`` seat map button.
    - Only admin can see this button.
- Item 3: 
    - Name of the seat map.
- Item 4: 
    - Users filter.
    - The default value is ``All users``.
    - Other values are names of other groups.
- Item 5:
    - Seat map box.
    - It includes item 3, item 4 item 5, item 6 and the default map.
- Item 6:
    - Users position on the seat map
    - Each user includes their name and their mini-avatar. 
- Item 7: 
    - Detail information of that user.
    - It includes item 8,9,10,11,12,13.
    - It's hidden by default.
- Item 8: 
    - A bigger avatar of that user.
- Item 9:
    - Label.
- Item 10:
    - Name of that user.
- Item 11:
    - Name of the group which that user is in.
- Item 12:
    - The user's phone numbers.
- Item 13:
    - The user's email.
- Item 14:
    - Vertical scrollbar.
    - It's only shown if the height of that seat map is bigger than the screen. 
- Item 15: 
    - Horizontal scrollbar.
    - It's only shown if the width of that seat map is bigger than the screen. 
 ### <a name="operations">Operations</a>
- When Item 1 is clicked: 
     - The Admin user will be redirected to [the "Edit seat map" page](https://github.com/cvn-intern-2018/seat-map/wiki/Arrange-seat) of that seat map.
- When Item 2 is clicked:
    - A confirmation pop-up will appear and ask the admin user if they truly want to delete that seat map.
![Arrange seat - Delete seat map](https://imgur.com/yS0coT7.jpg)
    - If they choose "Delete", that seat map will be deleted, then the page will redirect to the home view. If they choose "Cancel" the pop-up will disappear.
- When item 4's value is changed:
    - The seat maps will only display users who are in that group.
- When users drag on item 5:
    - The seat-map (include positions of the user and the default map) will scroll with the cursor. (you can read more about "Scroll by dragging at http://qnimate.com/javascript-scroll-by-dragging/ )
- When item 3 is on hover:
    - item 7 will be displayed.
- When users drag item 14:
    - The seat-map will scroll vertically.
- When users drag item 15:
    - The seat-map will scroll horizontally

 ### <a name="permissions">Permissions</a>
| Use          | View seat map | Add seat map | Delete seat map  | Edit seat map  |
| :-------------:|:------:|:------------:|:----:|:----:|
| Guest users     | :white_check_mark: | :x: | :x: |:x:|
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
