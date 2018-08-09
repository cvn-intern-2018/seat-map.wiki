* [Specification](#specification)
  * [Arrange seat](#arrange-seat)
  * [Arrange seat - Delete seat map](#arrange-seat-delete)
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
## <a name="arrange-seat">Arrange seat</a>
![Arrange seat](https://imgur.com/niJEZUi.jpg)

## <a name="summary">Summary</a>
When admin user created a new seat map or click on edit button of seat map, admin will be directed to this page. Admin will provide seat map name and image for the seat map arrangement.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Search for arranged user.
* Item-2: Buttons zoom in/out seat map.
* Item-3: Seat map name heading.
* Item-4: Text input field seat map name.
* Item-5: Checkbox toggle display name under arranged user's avatar.
* Item-6: Checkbox toggle display user group in arranged user's information box.
* Item-7: Search for not arranged user.
* Item-8: User list.
* Item-9: Arrange seat area.
* Item-10: Arranged user on seat map.
* Item-11: Arranged user's information box.
* Item-12: Button remove arranged user from seat map.
* Item-13: Button discard all unsaved change on seat map.
* Item-14: Button save changes on seat map.
* Item-15: Scrollbar to view large seat map or zoom.

### <a name="operations">Operations</a>
* Item-7: When admin types some text in the item-7, after 0.1s without changing, users in item-9 will be filtered to users have the name matched with the keywords.
* Item-2: When admin clicks on those button, the map image in item-9 will be zoom in/out, avatars of arranged users will follow to correct position but its size not change. There are 4 levels of zoom: x1 - x4 of viewport width.
  * As default zoom level is at x1.
  * While on x1 zoom, zoom-out button will be disabled.
  * While on x4 zoom, zoom-in button will be disabled.
* Item-4: Display seat map name in the box and allow to edit. This item is limited to 100 characters.
* Item-5: When admin toggles item-5:
  * If it unchecks the check box, names under avatar of arranged users will be hidden.
  * If it checks the check box, names under avatar of arranged users will be shown.
* Item-6: When admin toggles item-6:
  * If it unchecks the check box, user's group information in information box of arranged user will be hidden.
  * If it checks the check box, user's group information in information box of arranged user will be shown.
* Item-7: When admin types some text in the item-7, after 0.1s without changing, users in item-8 will be filtered to users have the name matched with the keyword excluding arranged users.
* Item-8: When admin drags a user from item-8:
  * If admin drops to item-9, that user will be disappeared from item-8 and appear on item-9.
  * If admin drops outside of item-9, that user will return to item-8.
* Item-10: 
  * When admin click on item-10 of a user, item-11 of that user will be shown. When admin click on item-10 again, item-11 of that user will be hidden.
  * When admin drags item-10 of a user:
    * If admin drops to item-9, that user will be move to new position where admin droped on item-9.
    * If admin drops to item-8, that user will be removed from item-9 and turn back to item-8.
    * If admin drops anywhere else, that user will return to old position.
* Item-12: When admin clicks on item-12 of an arraged user, a popup will display to confirm the removing. After confirmation, that user will be removed from item-9 and returns back to item-8.
* Item-13: When admin clicks on item-13, all unsaved change will be discard, then the page will be directed to detail page of that seat map.
* Item-14: When admin clicks on item-14, all changes will be validated and saved if all inputs passed the validation. Then, the site will be redirected to detail page of that seat map. Otherwise, errors will be prompted to the admin.
* Item-15: As default, the scrollbar is disable. when the seat map size is greater than the viewport, it will be enabled.
   
# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
### <a name="schema">Schema</a>
This feature require `seat_map` table.

#### <a name="new-table-description">Description</a>
* Update option settings and information about user arrangement of seat map when user press save button.
* Delete the seat map after user confirm to delete the seat map.

### Data
* Update

| seat_map |
|----------|
| UPDATE seat_map SET name = seatmap_name WHERE id = seatmap_id |

| user_seat |
|----------|
| INSERT INTO user_seat (seat_map_id, user_id, x, y) VALUES (seatmap_id, seat_info[i].user_id, seat_info[i].x, seat_info[i].i) |

* Delete

| seat_map |
|----------|
| DELETE FROM seat_map WHERE id = seatmap_id |

| user_seat |
|----------|
| DELETE FROM user_seat WHERE seat_map_id = seatmap_id |

## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
* GET /seatmap/edit/{seatmap_id}

| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | seatmap_id    | String  | Seat map ID       |

* POST /seatmap/edit

| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | _token        | String  | Hidden CSRF token |
| Add         | seatmap_id    | String  | Seat map ID       |
| Add         | seatmap_name  | String  | Seat map name     |
| Add         | seat_info     | String  | Information about setting and user seat in JSON format |

# <a name="restriction">Restriction</a>
None

# <a name="checklist">Checklist</a>

| Seat map title | Seat map setting | Expectation response |
|---|---|---|
| *<span style="color:gray">Empty</span>* | Any | Ask user to fill |
| Any | **<span style="color:red">Non-JSON**/**<span style="color:red">Invalid JSON</span>** | Warn user about system intervention, try to re-collect data and ask for re-submit |
| Any | **<span style="color:green">Valid</span>** | Save the image at `seat-map` folder with the name is the ID of the seat map.<br>Redirect to `Arrange seat` page|

* *<span style="color:gray">Empty</span>*: Leave the fill empty.
* Any: Filled by any data.
* **<span style="color:red">Non-JSON</span>**: A normal string without JSON format.
* **<span style="color:red">Invalid JSON</span>**: A JSON-formated string doesn't has required properties.
* **<span style="color:green">Valid</span>**: A string with JSON parsable and has required properties.