# AGRIDS
Agricultural Robotics Integrated Data Storage.

## Wiki Pages
* [Setup Instructions](https://github.com/LCAS/AGRIDS/wiki/Setup-Instructions)
* [AGRIDS API, Entities and Attributes](https://github.com/LCAS/AGRIDS/wiki/VISTA-API,-Entities-and-Attributes)
* [AGRIDS Web Application](https://github.com/LCAS/AGRIDS/wiki/AGRIDS-Web-Application)
* [AGRIDS Web Application‐ Visualise Data](https://github.com/LCAS/AGRIDS/wiki/AGRIDS-Web-Application%E2%80%90-Visualise-Data)
* [AGRIDS Web Application ‐ Create and Import Map Data](https://github.com/LCAS/AGRIDS/wiki/AGRIDS-Web-Application-%E2%80%90-Create-and-Import-Map-Data)
* [AGRIDS Web Application ‐ Admin](https://github.com/LCAS/AGRIDS/wiki/AGRIDS-Web-Application-%E2%80%90-Admin)

## Videos
[AGRIDS Demo Video](https://www.youtube.com/watch?v=8N8bEK5EBhI)

[AGRIDS Presentation](https://www.youtube.com/watch?v=CEKvy9WFA8E)

## Component Overview

The core of the AGRIDS architecture integrates [Fiware Orion](https://fiware-orion.readthedocs.io/en/master/), [Cygnus](https://fiware-cygnus.readthedocs.io/en/latest/), and a [MongoDB](https://www.mongodb.com/) database for data management, we use [MinIO](https://www.min.io/) data storage to store robot sensor data such as images and the [Zenoh](https://zenoh.io/) protocall to connect robots to the system. The front end web application serves as the interface for importing, storing, visualising, and exporting data to and from AGRIDS.

![flowchart](https://github.com/LCAS/AGRIDS/assets/6209386/35a2fee6-12c0-4017-b69d-ba13e399ace6)

