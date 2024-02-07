## [Route](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)
Routes are used to allow for the frontend to communicate with the backend 

All routes can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)

Each request from the frontend must match the HTTP Method and must provide the request body (request body will change depending on the route and will be provided for each route below)
More in-depth explanation of HTTP Method can be found [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

Below is a sample route, and every other possible route with the HTTP Method, route name, the required request body that needs to be fulfilled if needed, and an explanation of what the route does.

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

Auth Routes
-------------------------------- 
**OAuth2 Route** 
```
GET /oauth2
```
Redirects the user to google login, using a link that is generated using the oAuth2client.generateAuthUrl()

**oAuth2callback**
```
GET /oauth2callback
```
After the user logins using googles oAuth we receive a verified token and set the oAuth2 client with that token. We receive the users data from google, if the user is a new user we add it to the main user sheet, then we create a cookie called "user_data" that contains the info below: 
```
{
  uid: uid,
  firstName: firstName,
  lastName: lastName,
  email: email,
  picture: userInfo.data.picture,
  role: userRow?.get("Client Authority"),
  osis: userRow?.get("OSIS"),
  grade: userRow?.get("Grade"),
  isAuthenicated: true,
  ClubData: JSON.parse(userRow?.get("Club Data")),      
}
```

-------------------------------- 

## [Scripts](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts)
The Scripts can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts). This script is used to create the club folders and all the sheets and folders that are needed to run the project.