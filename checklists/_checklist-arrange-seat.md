# Checklist for submission on arrange seat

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