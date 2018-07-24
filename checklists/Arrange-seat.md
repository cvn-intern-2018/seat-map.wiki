# Checklist for actions on add seat map
| Action | Expectation response |
|---|---|
| Type in searchbox | After 0.5s without keyword changing, user list will be filtered to users which have name match/contain the keyword. |
| Check in `Display name` option | The names under arranged user's avatar will be displayed |
| Uncheck in `Display name` option | The names under arranged user's avatar will be hidden |
| Check in `Display group` option | The group in arranged user's information box will be displayed |
| Uncheck in `Display group` option | The group in arranged user's information box will be hidden |
| Type in width box option | If the value is not a number, the width of arranged user's avatar will be set to 50px. Else, if the number is in the range of 10-200 the width of arranged user's avatar will be set to that number, else it will be set to the nearest number in the range.  |
| Drag a user from user list and drop on arrange seat area| Users on user list are dragable.<br> A user on drag will be disappeared on user list and follow pointer position.<br>A user being dropped on arrange seat area will be appeared on  arrange seat area.<br>A user being dropped outside of the arrange seat area will be returned to user list.|
| Hover on an user in arrange seat area| A information box will appear above the user avatar with information of that user. |
| Click on `Remove` button in information box of an user on arrange seat area | That user will be remove from arrange seat area and return to user list.|
| Click on `Save` button | Submit information will be check and submit to the system |
| Click on `Cancel` button | All unsaved changes will be discarded |
| Click on `Delete` button | Popup confirm deletion will be show and ask the admin for the confirmation |
| Click `Delete` button on confirmation box | Delete the seat map and redirect to `Admin home` page |
| Click `Cancel` button on confirmation box | Hide the confirmation box and continue on `Arrange seat` page.


# Checklist for submission on arrange seat

| Seat map title | Seat map setting | Expectation response |
|---|---|---|
| *<span style="color:gray">Empty</span>* | Any | Ask user to fill |
| Any | **<span style="color:red">Non-JSON**/**<span style="color:red">Invalid JSON</span>** | Warn user about system intervention, try to re-collect data and re-submit |
| Any | **<span style="color:green">Valid</span>** | Save the image at `seat-map` folder with the name is the ID of the seat map.<br>Redirect to `Arrange seat` page|

* *<span style="color:gray">Empty</span>*: Leave the fill empty.
* Any: Filled by any data.
* **<span style="color:red">Non-JSON</span>**: A normal string without JSON format.
* **<span style="color:red">Invalid JSON</span>**: A JSON-formated string doesn't has required properties.
* **<span style="color:green">Valid</span>**: A string with JSON parsable and has required properties.