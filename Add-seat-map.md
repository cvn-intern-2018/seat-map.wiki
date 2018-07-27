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
![Add seat map](https://imgur.com/rv5V6DL.jpg)

## <a name="summary">Summary</a>
When admin user click on `Add seat map` button, admin will be directed to this page. Admin will provide seat map name and image for the seat map arrangement.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Page heading.
* Item-2: Notify text about input errors.
* Item-3: Labels.
* Item-4: Text marker required field.
* Item-5: Text input field seat map name.
* Item-6: File input field seat map image.
* Item-7: Cancel button.
* Item-8: Create seat map button.
* Item-9: Text note for seat map image file.

### <a name="operations">Operations</a>
* Item-2: Only display when there are exceptions with inputs user submitted, including:
  * Seat map name must not empty.
  * Seat map image must not empty.
  * Unsupported file type, please try another file.
  * The dimensions of the image is too small, please try another image has width and height larger than 500 pixel.
  
  Conditions for exceptions are in item-9.
* Item-5: This item is limited to 100 characters.
* Item-6: When user clicks on `Browser` button, a dialog will appear allow user to select an image file from local computer to use as the seat map.
  * Supported file types are jpg, png. gif, bmp.
  * Maximum file size is 5MB.
* Item-7: When user clicks on, the browser will be redirect to the home page.
* Item-8: When user clicks on:
  * If user has provided all the information, data will be saved to the database and its ID will be used as the name for seat map image after uploading to the server; image will be stored at `/public/seat-map` user will be directed to [Arrange seat](Arrange-seat) page.
  * If user provided a file which is not supported, the page will reload and item-2 will have a notification about file type support.
  * If user has not providing data in item-5 or item-6, user will be prompted right on that site.
  ![Add seat map - empty seat map name](https://imgur.com/32w7mHr.jpg)
  ![Add seat map - empty seat map image](https://imgur.com/qbjzw35.jpg)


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

| Change type | Parameters | Value | Note |
|---|---|---|---|
| Add | _token | String | Hidden CSRF token |
| Add | seatmap_name | String | Seat map name |
| Add | seatmap_image | String | Content of seat map image |

# <a name="restriction">Restriction</a>
None

# <a name="checklist">Checklist</a>
View checklist at [Checklist add seat map](_checklist-add-seat-map)