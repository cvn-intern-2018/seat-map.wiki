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

# Specification
## Login component
![Login component](https://i.imgur.com/rODYua2.jpg)
## Summary
When user hove on `Login` item on menu, login component will appear. User need to enter username or email and password then press Enter or click on Login button.
### Item descriptions
* Item-1: Login menu item.
* Item-2: Username or email input field.
* Item-3: Password input field.
* Item-4: Login button.
### Operations
* Item-1: When user hover on, login popup is appeared.
* Item-4: When user click on, login information will be sent for authentication.
  * If username/email and password matched, user will be redirected to admin home.
  * If username/email and password mismatched, user will be redirect to login page with error message and will be asked to provide login information again.
  * If user provide only 1 of 2 field or nothing, user will be prompted to add missing fields right on the current site .
## Parameters of request:
### List
| Change type   | Parameters        | Value   | Note                      |
|---------------|-------------------|---------|---------------------------|
| Add           | _token            | String  | Hidden CSRF token         |
| Add           | identity          | String  | Username or email of user |
| Add           | password          | String  | User's password           |

# Restriction
None.