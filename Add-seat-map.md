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
* [Checklist](#checklist)

# <a name="specification">Specification</a>
## <a name="add-seat-map">Add seat map</a>
![Add seat map](https://imgur.com/V2JWh0e.jpg)

## <a name="summary">Summary</a>
When admin user click on `Add seat map` button, admin will be directed to this page. Admin will provide seat map name and image for the seat map arrangement.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Page heading.
* Item-2: Notify text about input errors.
* Item-3: Labels.
* Item-4: Text input field seat map name .
* Item-5: File input field seat map image.
* Item-6: Create seat map button.

### <a name="operations">Operations</a>
* Item-2: Only display when there are exceptions with inputs user submitted.
* Item-4: This item accepts alphanumeric, space, slash, hyphen, parentheses and square brackets characters.
* Item-5: When user click on `Browser` button, a dialog will appear allow user to select an image file from local computer to use as the seat map. Supported file type are jpg.
  * If user provided a file which is not supported, user will be prompted to try another file.
* Item-6: When user click on:
  * If user has provided all the information, data will be saved to the database and its ID will be used as the name for seat map image after uploading to the server; image will be stored at `/public/seat-map` user will be directed to [Arrange seat](Arrange-seat) page.
  * If user has not providing data in item-4 or item-5, user will be prompted right on that site.

# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
### <a name="schema">Schema</a>
This feature require to change data on `seat_map` table.

#### <a name="new-table-description">Description</a>
Insert new entry to table seat_map with seatmap_name is provided by user and ID will be incremented automatically.

### <a name="data">Data</a>

* Insert

| seat_map |
|---|
| INSERT INTO seat_map (name) VALUES (seatmap_name)|
Returned ID of this entry will be used as the name of the seat map image user uploaded.

## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
* POST /seatmap/add

| Change type   | Parameters        | Value   | Note                      |
|---------------|-------------------|---------|---------------------------|
| Add           | _token            | String  | Hidden CSRF token         |
| Add           | seatmap_name      | String  | Seat map name             |
| Add           | seatmap_image     | URL     | Temporary path of seat map image after uploaded   |


# <a name="restriction">Restriction</a>
User need to logged in and has administrator privilege.

# <a name="checklist">Checklist</a>
View checklist at [Checklist add seat map](_checklist-add-seat-map)