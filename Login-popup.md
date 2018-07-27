* [Specification](#specification)
  * [Login popup](#login-popup)
  * [Summary](#summary)
    * [Item descriptions](#item-descriptions)
    * [Operations](#operations)
* [Internal specification](#internal)
  * [Schema, data](#schema-data)
  * [Parameters of request](#param)
    * [List](#list)
* [Restriction](#restriction)
* [Checklist](#checklist)

# <a name="specification">Specification</a>
## <a name="login-popup">Login popup</a>
![Login component](https://i.imgur.com/rODYua2.jpg)
## <a name="summary">Summary</a>
When user hove on `Login` item on menu, login component will appear. User need to enter username or email and password then press Enter or click on Login button.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Login menu item.
* Item-2: Username or email input field.
* Item-3: Password input field.
* Item-4: Login button.

### <a name="operations">Operations</a>
* Item-1: When user clicks on, login popup will be shown/hidden.
* Item-4: When user click on, login information will be sent for authentication.
  * If username/email and password matched, user will be redirected to [Admin home](Admin-home) page.
  * If username/email and password mismatched, user will be redirect to login page with error message and will be asked to provide login information again.
  * If user provide only 1 of 2 field or nothing, user will be prompted to add missing fields right on the current site .

# <a name="internal">Internal specification</a>
## <a name="schema-data">Schema, data</a>
None

## <a name="param">Parameters of request:</a>
### <a name="list">List</a>
* POST /login

| Change type   | Parameters        | Value   | Note                      |
|---------------|-------------------|---------|---------------------------|
| Add           | _token            | String  | Hidden CSRF token         |
| Add           | identity          | String  | Username or email of user |
| Add           | password          | String  | User's password           |

# <a name="restriction">Restriction</a>
None.

# <a name="checklist">Checklist</a>
View checklist at [Checklist login page](_checklist-login-page)