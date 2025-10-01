### Create a Map

To create a new vineyard map from scratch, under the create menu click create map. Here polygons, lines and points cna be drawn on a map to represent the vineyard features. Click the Edit Properoies / Edit Geometries button to switch between editing the shapes or editing the properties of the shapes.

### Edit Map
To edit a map already stored in the database, under the create menu click create map. Here the same as the creea map page the shapes can be edited. Click the Edit Properoies / Edit Geometries button to switch between editing the shapes or editing the properties of the shapes.

### Import Data
Data can be imported to AGRIDS in GeoJSON, Shapefile format, as outlined on the revent pages in the import menu.

Data can also be imported as  CSV of vine rows in three ways.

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

