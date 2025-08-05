# AGRIDS
Agricultural Robotics Integrated Data Storage.

## Wiki Pages
* [Setup Instructions](https://github.com/LCAS/AGRIDS/wiki/Setup-Instructions)
* [VISTA API, Entities and Attributes](https://github.com/LCAS/AGRIDS/wiki/VISTA-API,-Entities-and-Attributes)

## Component Overview

![flowchart](https://github.com/LCAS/AGRIDS/assets/6209386/35a2fee6-12c0-4017-b69d-ba13e399ace6)

## Videos
[AGRIDS Demo Video](https://www.youtube.com/watch?v=8N8bEK5EBhI)

[AGRIDS Presentation](https://www.youtube.com/watch?v=CEKvy9WFA8E)

## Web Application
The web app is the interface to import, store, visualise and export data to and from AGRIDS.

### Import Data
Currently, data can be created and imported to AGRIDS in three ways.

#### 1. Creating a vineyard map from scratch.
Points, lines and polygons can be drawn on the map to represent blocks, vine rows and also other infrastructure such as buildings and storage tanks, using the buttons on the top right of the map.

Once the features have been drawn, click on the edit properties button.
Click on a shape, e.g. block polygon, to enter the details of the block, such as name, variety etc.

To switch back to editing the shapes and to add more polygons, lines and points click on the edit geometries button.

To save enter a unique vineyard ID and click save to store in AGRIDS.

![341361508-9fce845b-a42d-4e6e-a86e-ade7949637a4](https://github.com/LCAS/AGRIDS/assets/6209386/ce1c64f2-949d-422d-a6b5-df30579beb30)

#### 2. Import vine rows with labelled end posts as a CSV file.
To import a CSV file, the columns must be in the format: Latitude, Longitude, Row, where Row is a number corresponding to the row numbering system used by the vineyard; there must only be two latitude and longitude points with the same row number.

| Latitude | Longitude | Row |
| -------- | --------- | --- |
| 53.555   | -0.555    | 1   |
| 53.566   | -0.566    | 1   |
| 53.577   | -0.577    | 2   |
| 53.588   | -0.588    | 2   |

Once the CSV file has been uploaded the rows are shown on the map.

Other features such as blocks and infrastructure, can be added to the map as described above.

To save enter a unique vineyard ID and click save to store in AGRIDS.

![341364045-8731e3cc-8829-4f52-848f-31cadfee8b0f](https://github.com/LCAS/AGRIDS/assets/6209386/b0f02681-adb2-4f70-acaa-6a90fa9909c5)

#### 3. Import vine rows with unlabelled end posts as a CSV file.
To import a CSV file without the row end posts having labels, the file columns must be in the format: Latitude, Longitude.

| Latitude | Longitude |
| -------- | --------- |
| 53.555   | -0.555    |
| 53.566   | -0.566    |
| 53.577   | -0.577    |
| 53.588   | -0.588    |

Once the CSV file has been uploaded, the end posts are shown on the map as yellow points.

If the orientation of all the rows is the same simply click on edit properties, then click on two points that represent a row's end posts.

If the orientation of all the rows is not the same draw polygons around blocks of vine rows. When this is complete, click on edit properties, then click on two points that represent a row's end posts in each polygon.

Click on generate lines, tand he rows will be created connecting the rows' end posts.

If the points turn red, the post has not been connected to another post. Click on edit geometries and move the lines to connect misaligned rows.

Other features, such as blocks and infrastructure, can be added to the map as described above.

To sa,ve enter a unique vineyard ID and click save to store in AGRIDS.

![341366844-63dc7bdf-7751-49d5-acc9-b6929b7d0d71](https://github.com/LCAS/AGRIDS/assets/6209386/8b8b45f3-9a3e-4614-8117-703f8f896a0d)

### Visualise Data
Data stored in AGRIDS can be visualised on the map, and data layers can be shown and hidden by clicking the checkboxes in the menu (click the green menu button on the top left of the page to show and hide the menu).

The vineyard to visualise can be selected from the dropdown box.

Properties of the features can be shown by clicking on the feature in the map.

Data computed for the whole vineyard and for each block are tabulated below the map.

<img width="376" height="694" alt="image" src="https://github.com/user-attachments/assets/16ad1b26-a900-41b2-b71a-255ff5331aa1" />

### Export Data
Data stored in AGRIDS can be exported in different formats.

A GeoJSON file is created depending on the data layers selected by the checkboxes, and the selected features and their properties are then explored.

The computed vineyard and block data can be exported as a PDF report.

Navigation and topological maps can be exported as specific robotic formats and as a KML file.

<img width="264" height="148" alt="image" src="https://github.com/user-attachments/assets/e4437d27-6a06-4ad2-afaa-eba97671b2e7" />