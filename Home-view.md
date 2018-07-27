* [Specification](#specification)
  * [Home view](#home-view)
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
## <a name="home-view">Home view</a>
![alt text](https://i.imgur.com/ml09X8A.png "Guest - Homeview")
### <a name="summary">Summary</a>
- Guest users can see the seat maps list.
- Admin user can see the seat maps list, add, delete or edit each seat map.
### <a name="item-descriptions">Item descriptions</a>
- Item 1: 
    - Search box for seat maps.
    - The default value is Null and the placeholder is "Name or keywords".
    - Input value: Seat map's name or keywords
      - valid format: utf-8 Unicode characters
- Item 2: 
    - Search button.
- Item 3:
    - ``New map`` button.
    - Only the admin user can see this button.
- Item 4: 
    - Seat map.
    - Each seat map includes the item 6, 7, 8, 9.
- Item 5:
    - Seat maps list box.
    - Each box includes 8 seat maps except the box on the last page ( minimum is 1 and maximum is 8).
    - Seat maps box is sorted by date created (descending from left to right and from up to down ) 
- Item 6: 
    - ``Edit seat map`` button.
    - Only the admin user can see this button.
    - It's hidden by default.
- Item 7:
    - ``Remove seat map`` button.
    - Only the admin user can see this button.
    - It's hidden by default.
- Item 8: 
  - Name of the seat map.
- Item 9
  - The default map of the seat map.
- Item 10:
  - ``Previous page`` button.
  - If the current page number is "1", this button cant be clicked.
- Item 11:
  - Page buttons.
  - The button of the current page's background is black, others are grey.
- Item 12:
  - ``Next page`` button.
  - If the current page number is the last page number, this button can't be clicked.
>Item 10,11,12 are used for pagination of the seat maps list, you can read more about pagination here: https://en.wikipedia.org/wiki/Pagination#Pagination_in_word_processing,_desktop_publishing,_and_digital_typesetting

 ### <a name="operations">Operations</a>

- When item 1 is submitted (press ``Enter``) or when users click on item 2:
    - The seat maps list will only display seat maps which have those keywords in its name.
- When Item 3 is clicked: 
    - The admin user will be redirected to [the "Add seat map" page](https://github.com/cvn-intern-2018/seat-map/wiki/Add-seat-map).
- When item 4 is clicked: 
    - Users will be redirected to [the "Seat map detail" page](https://github.com/cvn-intern-2018/seat-map/wiki/Seat-map-detail) of that seat map.
- When Item 4 is on hover:
    - Item 6 and item 7 will be shown.
    - Item 4 will be enlarged.
- When Item 6 is clicked:
    - The Admin user will be redirected to [the "Edit seat map" page](https://github.com/cvn-intern-2018/seat-map/wiki/Arrange-seat) of that seat map.
- When Item 7 is clicked: 
    - A confirmation pop-up will appear and ask the admin user if they truly want to delete that seat map.
![alt text](https://i.imgur.com/knFbroT.png?1 "Delete pop-up")
    - If they choose ``Delete``, that seat map will be deleted, then the page will be reloaded. If they choose "Cancel" the pop-up will disappear.
- When Item 10 is clicked: 
    - Users will be redirected to the current page number -1.
- When Item 11 is clicked: 
    - Users will be redirected to that page number.
- When Item 12 is clicked: 
    - Users will be redirected to the current page number +1.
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
- GET /home/
  
| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | search    | String  | Name or keywords of the seat map which users want to search |
| Add         | page    | Int  | Page number |

# <a name="restriction">Restriction</a>
none