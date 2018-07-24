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
![alt text](https://i.imgur.com/B6xrwGV.png "Guest - Homeview")
### <a name="summary">Summary</a>
- Guest users can see the seat maps list.
- Admin user can see the seat maps list, add, delete or edit each seat map.
### <a name="item-descriptions">Item descriptions</a>
- Item 1: 
    - Search box for seat maps.
    - The default value is Null.
    - Input value: Seat map's name or keywords (a-z, A-Z, 1-9).
- Item 2:
    - Seat maps page, each page includes at least 1 and at most 8 seat maps.
    - Seat maps are sorted by date created (descending).
- Item 3: 
    - Seat map.
    - Each seat map includes its name and minimap.
- Item 4: 
    - Page navigation.
    - The default page is page 1.
    - Users are unavailable to click the ``prev`` button if they are on page 1.
    - Users are unavailable to click the ``next`` button if they are on the last page.
- Item 5:
    - ``New map`` button.
    - Only admin can see this button.
- Item 6: 
    - ``Remove seat map`` button.
    - Only admin can see this button.
    - It's only shown when the seat map is on hover.
- Item 7: 
    - ``Edit seat map`` button.
    - Only admin can see this button.
    - It's only shown when the seat map is on hover.
 ### <a name="operations">Operations</a>

- When item 1 is submitted (press ``Enter`` or click the ``search`` button):
    - The seat maps list will only display seat maps which have those keywords in its name.
- When Item 3 is clicked:
    - Users (include admin) will be redirected to its detail page.
- When Item 5 is clicked: 
    - Admin will be redirected to the "Add seat map" page.
- Item 4: When users click on
    - The ``page number`` buttons: it will redirect to that page number.
    - The ``prev`` button: it will redirect to the current page number - 1.
    -  The ``next`` button: it will redirect to the current number + 1.
- When Item 6 is clicked:

    - A confirmation pop-up will appear and ask the admin user if they truly want to delete that seat map.
![alt text](https://i.imgur.com/knFbroT.png?1 "Delete pop-up")
    - If they choose ``Delete``, that seat map will be deleted, then the page will be reloaded.
- When Item 7 is clicked: 
    - admin will be redirected to the "Edit seat map" page.
 ### <a name="permissions">Permissions</a>
| Use           | Add seat map  | Delete seat map  | Edit seat map  |
| :-------------:|:------------:|:----:|:----:|
| Guest users     | :x: | :x: |:x:|
| Admin      | :white_check_mark:      |   :white_check_mark: |:white_check_mark: |

# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
### <a name="schema">Schema</a>
This feature interact with `seat_map` table.
#### <a name="new-table-description">Description</a>
- Delete the seat map when the admin user click ``Delete`` button.
### Data
none
## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
- action /home
  
| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | search    | String  | Name or keywords of the seat map which users want to search |

# <a name="restriction">Restriction</a>
none
