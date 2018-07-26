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
![Arrange seat](https://imgur.com/SI3pMcR.jpg)
## <a name="arrange-seat-delete">Arrange seat - Delete seat map</a>
![Arrange seat - Delete seat map](https://imgur.com/yS0coT7.jpg)

## <a name="summary">Summary</a>
When admin user created a new seat map or click on edit seat map button, admin will be directed to this page. Admin will provide seat map name and image for the seat map arrangement.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Text input field seat map name.
* Item-2: User list.
* Item-3: User search field.
* Item-4: Checkbox toggle display name under arranged user's avatar.
* Item-5: Checkbox toggle display user group in arranged user's information box.
* Item-6: Buttons zoom in/out seat map.
* Item-7: Arrange seat area.
* Item-8: Arranged user on seat map.
* Item-9: Arranged user's information box.
* Item-10: Button remove arranged user from seat map.
* Item-11: Scrollbar to view large seat map or zoom.
* Item-12: Button discard all unsaved change on seat map.
* Item-13: Button delete seat map.
* Item-14: Button save changes on seat map.

### <a name="operations">Operations</a>
* Item-1: Display seat map name in the box and allow to edit. This item accept alphanumeric, space, slash, hyphen, parentheses and square brackets characters.
* Item-2: When admin drags a user from item-2:
  * If admin drops to item-7, that user will be disappeared from item-2 and appear on item 7.
  * If admin drops outside of item-7, that user will return to item-2.
* Item-3: When admin types some text in the item-3, after 0.5s without changing, users in item-2 will be filtered to users have the name matched with the keyword excluding arranged users.
* Item-4: When admin toggles item-4:
  * If it unchecks the check box, names under avatar of arranged users will be hidden.
  * If it checks the check box, names under avatar of arranged users will be shown.
* Item-5: When admin toggles item-5:
  * If it unchecks the check box, user's group information in information box of arranged user will be hidden.
  * If it checks the check box, user's group information in information box of arranged user will be shown.
* Item-6: When admin clicks on those button, the map image in item-7 will be zoom in/out, avatars of arranged users will follow to correct position but its size not change. There are 4 levels of zoom: x1 - x4 of viewport width.
* Item-8: 
  * When admin hovers on item-8 of a user, item-9 of that user will be shown. When admin leaves the mouse from item-8 and item-9 of a user, item-9 of that user will be hidden.
  * When admin drags item-8 of a user:
    * If admin drops to item-7, that user will be move to new position where admin droped on item-7.
    * If admin drops outside of item-7, that user will return to item-2.
* Item-10: When admin clicks on item-10 of an arraged user, that user will be removed from item-7 and returns back to item-2.
* Item-11: As default, the scrollbar is disable. when the seat map size is greater than the viewport, it will be enabled.
* Item-12: When admin clicks on item-12, all unsaved change will be discard, then the page will be directed to detail page of that seat map.
* Item-13: When admin clicks on item-13, a popup of [Delete seat map](#arrange-seat-delete) will appear to confirm that admin really want to delete that seat map.
  * If admin clicks on item-1 of the popup, the seat map will be delete and the site will be directed to Admin home.
  * If admin clicks on item-2 of the popup, the popup will be disappeared and admin can continue to arrange the seat map.
* Item-14: When admin clicks on item-14, all changes will be validated and saved if all inputs passed the validation. Then, the site will be redirected to detail page of that seat map. Otherwise, errors will be prompted to the admin.
   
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
| UPDATE seat_map SET name = seatmap_name, setting = seat_info WHERE id = seatmap_id |

* Delete

| seat_map |
|----------|
| DELETE FROM seat_map WHERE id = seatmap_id |

## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
* Action /seatmap/edit/{seatmap_id}

| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | seatmap_id    | String  | Seat map ID       |

* Action /seatmap/save/{seatmap_id}

| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | _token        | String  | Hidden CSRF token |
| Add         | seatmap_id    | String  | Seat map ID       |
| Add         | seatmap_name  | String  | Seat map name     |
| Add         | seat_info     | String  | Information about setting and user seat in JSON format |

* Action /seatmap/delete/{seatmap_id}

| Change type | Parameters    | Value   | Note              |
|-------------|---------------|---------|-------------------|
| Add         | _token        | String  | Hidden CSRF token |
| Add         | seatmap_id    | String  | Seat map ID       |

# <a name="restriction">Restriction</a>
User need to logged in and has administrator privilege.
# <a name="checklist">Checklist</a>
View checklist at [Checklist arrange seat](_checklist-arrange-seat)