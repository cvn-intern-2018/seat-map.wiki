* [Specification](#specification)
  * [Add seat map](#add-seat-map)
  * [Summary](#summary)
    * [Item descriptions](#item-descriptions)
    * [Operations](#operations)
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
## <a name="add-seat-map">Add seat map</a>
![Add seat map](https://imgur.com/WAOELuE.jpg)

## <a name="summary">Summary</a>
When admin user click on `Add seat map` button, admin will be directed to this page. Admin will provide seat map name and image for the seat map arrangement.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Seat map name field.
* Item-2: Seat map image field.
* Item-3: Create seat map button.

### <a name="operations">Operations</a>
* Item-2: When user click on `Browser` button, a dialog will appear allow user to select an image file from local computer.
* Item-3: When user click on:
  * If user has provided all the information, user will be directed to [Arrange seat](Arrange-seat) page.
  * If user has not provide seat map name or image, user will be promted right on that site.

# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
### <a name="schema">Schema</a>
#### <a name="new-table">Schema - New tables</a>
##### <a name="new-table-operations">Operations on this table</a>
* Insert

| seat_map |
|---|
| INSERT INTO seat_map (name) VALUES (seatmap_name)|

##### <a name="new-table-description">Description</a>
Insert new entry to table seat_map with seatmap_name is provided by user and ID auto increment.

Returned ID of this entry will be use as the name of the seat map image user uploaded.

#### <a name="modify-table">Schema - Modifying tables</a>
None

#### <a name="delete-table">Schema - Deleting tables</a>
None

### <a name="data">Data</a>
None

## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
| Change type   | Parameters        | Value   | Note                      |
|---------------|-------------------|---------|---------------------------|
| Add           | _token            | String  | Hidden CSRF token         |
| Add           | seatmap_name      | String  | Seat map name             |
| Add           | seatmap_image     | URL     | Temporary path of seat map image after uploaded   |


# <a name="restriction">Restriction</a>
User need to logged in and has administrator privilege.
