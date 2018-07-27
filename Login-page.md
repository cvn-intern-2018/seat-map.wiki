* [Specification](#specification)
  * [Login page](#login-page)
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
## <a name="login-page">Login page</a>
![Login page](https://imgur.com/ebnBOFg.jpg)
![Login page - empty user name](https://imgur.com/KJrUvga.jpg)
![Login page - empty password](https://imgur.com/rD2YXPr.jpg)

## <a name="summary">Summary</a>
When user acces this page by URL or had an incorrect login attemp, user will be redirect to this page. User need to enter username or email and password then press Enter or click on Login button to login to the site.

### <a name="item-descriptions">Item descriptions</a>
* Item-1: Login errors notify text. (will not be show if user access this page by URL).
* Item-2: Username or email input field.
* Item-3: Password input field.
* Item-4: Login button.

### <a name="operations">Operations</a>
* When user access this page by URL:
  * If user has not logged in yet, this page will be shown.
  * If user has logged in, user will be redirected to [Admin home](Admin-home) page.
* When user is redirected to this page by a failed login:
  * Item-1 will be shown to prompt user check to the login information.
* Item-4: When user click on, login information will be sent for authentication.
  * If username/email and password matched, user will be redirected to admin home.
  * If username/email and password mismatched, user will be ask to re-check and enter correct login information.
  * If user provide only 1 of 2 field or nothing, user will be prompted to add missing fields.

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