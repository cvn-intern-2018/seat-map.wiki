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
![alt text](https://i.imgur.com/9fUOOdk.png "Guest - Homeview")
### <a name="summary">Summary</a>
- Guest users can see the seat maps list.
- Admin user can see the seat maps list, add, delete or edit each seat map.
### <a name="item-descriptions">Item descriptions</a>
- Item 1: 
    - Search box for seat maps.
    - The default value is Null and the placeholder is "Name or keywords".
    - Input value: Seat map's name or keywords
      - valid format: utf-8 unicode characters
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
    - Each box includes 8 seat maps except the box on the last page ( it can have minimize is 1 and maximum is 8).
    - Seat maps box is sorted by date created (descending from left to right and from up to down ) 
- Item 6: 
    - ``Remove seat map`` button.
    - Only admin can see this button.
    - It's only shown when the seat map is on hover. 
- Item 7: 
    - ``Edit seat map`` button.
    - Only admin can see this button.
    - It's only shown when the seat map is on hover.
- Item 8: 
  - Name of the seat map.
- Item 9
  - The default map of the seat map.
- Item 10:
  - ``Previous page`` button.
- Item 11:
  - Page button.
  - The button of the current page's background is black, orthers is grey.
- Item 12:
  - ``Next page`` button.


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
none
#### <a name="new-table-description">Description</a>
none
### Data
none
## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
- GET /home
  
| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | search    | String  | Name or keywords of the seat map which users want to search |

# <a name="restriction">Restriction</a>
none
