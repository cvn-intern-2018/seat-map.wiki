* [Specification](#specification)
  * [Arrange seat](#arrange-seat)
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
## <a name="arrange-seat">Arrange seat</a>
![Login page](https://imgur.com/V7OlsM8.jpg)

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
* Item-12: Reject all unsaved change on seat map.
* Item-13: Delete seat map.

### <a name="operations">Operations</a>

   
# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
### <a name="schema">Schema</a>
#### <a name="new-table">Schema - New tables</a>
##### <a name="new-table-operations">Operations on this table</a>

##### <a name="new-table-description">Description</a>

#### <a name="modify-table">Schema - Modifying tables
None

#### <a name="delete-table">Schema - Deleting tables
None

## <a name="param">Parameters of request:</a>
### <a name="list">List</a>

# <a name="restriction">Restriction</a>
User need to logged in and has administrator privilege.
