## [Route](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)
Routes are used to allow for the frontend to communicate with the backend 

All routes can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)

Each request from the frontend must match the HTTP Method and must provide the request body (request body will change depending on the route and will be provided for each route below)
More in-depth explanation of HTTP Method can be found [Here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

Below is a sample route, and every other possible route with the HTTP Method, route name, and the required request body that needs to be fulfilled.

Sample Route
-------------------------------- 
``` 
[HTTP Method] "/routeName"

req.body 
{
 "uuid": "sampleUuid"
 "clubName: "sampleClubName"
 "year": "sampleYear"
}
```
-------------------------------- 

## [Scripts](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts)
The Scripts can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts). This script is used to create the club folders and all the sheets and folders that are needed to run the project.