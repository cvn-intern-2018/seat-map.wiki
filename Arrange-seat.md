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
![Arrange seat](https://imgur.com/V7OlsM8.jpg)
## <a name="arrange-seat-delete">Arrange seat - Delete seat map</a>
![Arrange seat - Delete seat map](https://imgur.com/yS0coT7.jpg)

## <a name="summary">Summary</a>
When admin user click on `Add seat map` button, admin will be directed to this page. Admin will provide seat map name and image for the seat map arrangement.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Seat map name.
* Item-2: User list.
* Item-3: User search field.
* Item-4: Display name under arranged user's avatar.
* Item-5: Display user group in arranged user's information box.
* Item-6: Set the size of arranged user's avatar.
* Item-7: Arrange seat area.
* Item-8: Arranged user on seat map.
* Item-9: Arranged user's information box.
* Item-10: Remove arranged user from seat map.
* Item-11: Save changes on seat map.
* Item-12: Discard all unsaved change on seat map.
* Item-13: Delete seat map.

### <a name="operations">Operations</a>
* When admin click on `Edit seat map` button or after create seat map, admin will be directed to this page.
* Item-2: When admin drag a user from item-2 and drop to item-7, that user will be disappeared from item-2 and appear on item 7.
* Item-3: When admin typing some text in the item-3, users in item-2 will be filtered to users have the name matched with the keyword excluding arranged users.
* Item-4: When admin toggle item-4, user name under avatar of arranged user will be shown/hidden.
* Item-5: When admin toggle item-5, user's group information in information box of arranged user will be shown/hidden.
* Item-6: When user change the value of item-6:
  * If the value is a number:
    * If the value in the range of 10-200 size of arranged users's avatar will be set to this number.
    * Else the value will be set to the 10 if the value smaller than 10 or 200 if the value greater than 200.
  * If the value is not a number, size of arranged users's avatar will be set to 50 as default.
* Item-8: When admin hover on item-8, user's information box will be shown. When admin leave the mouse from item-8, user's information box will be hidden.
* Item-10: When admin click on item-10, arranged user will be removed from item-7 and return back to item-2.
* Item-11: When admin click on item-11, all changed will be saved and the site will be directed to detail page of that seat map.
* Item-12: When admin click on item-12, all unsaved change will be discard, then the page will be directed to detail page of that seat map.
* Item-13: When admin click on item-13, a popup of [Delete seat map](#arrange-seat-delete) will appear to confirm that admin really want to delete that seat map.
  * If admin click on item-1 of the popup, the seat map will be delete and the site will be directed to Admin home.
  * If admin click on item-2 of the popup, the popup will be disappeared and admin can continue to arrange the seat map.

   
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