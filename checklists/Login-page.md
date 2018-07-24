# Checklist for submission on login page
| Username or email | Password | Expectation response |
|---|---|---|
| *<span style="color:gray">Empty</span>* | *<span style="color:gray">Empty</span>* | Ask user to fill |
| *<span style="color:gray">Empty</span>* | Any | Ask user to fill |
| Any | *<span style="color:gray">Empty</span>* | Ask user to fill |
| **<span style="color:red">Invalid</span>** | Any | `Login` page with wrong format notification |
| **<span style="color:green">Valid/Semi-valid</span>** | **<span style="color:red">Mismatch</span>** | `Login` page with mismatch notification|
| **<span style="color:green">Valid</span>** | **<span style="color:green">Match</span>** | Redirect to `Admin home` |

* *<span style="color:gray">Empty</span>*: Leave the fill empty.
* Any: Filled by any data.
* **<span style="color:red">Invalid</span>**: An username or email which not following format.
* **<span style="color:green">Semi-valid</span>**: An right formatted email or username which is not available in database.
* **<span style="color:green">Valid</span>**: An right formatted email or username which is available in database.
*  **<span style="color:red">Mismatch</span>**: A password different from the one given user was set. 
*  **<span style="color:green">Match</span>**: A password same as the one given user was set. 