# Checklist for submission on add seat map
| Seat map title | Seat map image | Expectation response |
|---|---|---|
| *<span style="color:gray">Empty</span>* | *<span style="color:gray">Empty</span>* | Ask user to fill |
| *<span style="color:gray">Empty</span>* | Any | Ask user to fill |
| Any | *<span style="color:gray">Empty</span>* | Ask user to fill |
| Any | **<span style="color:red">Invalid</span>** | `Add seat map` page with corresponding notifications |
| Any | **<span style="color:green">Valid</span>** | Save the image at `seat-map` folder with the name is the ID of the seat map.<br>Redirect to `Arrange seat` page|

* *<span style="color:gray">Empty</span>*: Leave the fill empty.
* Any: Filled by any data.
* **<span style="color:red">Invalid</span>**: An file which is not an image file, not in the supported file list, file size is larger than 5MB or image dimension is smaller than 500x500 pixel.
* **<span style="color:green">Valid</span>**: An right formatted email or username which is available in database.