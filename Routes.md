
# Table Of Contents
- [Route](#route)
    - [Sample Route](#sample-route)
- [Auth](#Auth-Routes)
- [Club Data](#club-data-Routes)
- [Update Attendance](#Update-Attendance)
- [Add/Delete Club Meeting](#Add/Delete-club-Meeting)
- [Scripts](#scripts)

## [Route](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)
Routes are used to allow for the frontend to communicate with the backend. 

All routes can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts).

Each request from the frontend must match the HTTP Method and must provide the request body (request body will change depending on the route and will be provided for each route below).
More in-depth explanation of HTTP Method can be found [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods).

Below is a sample route, and every other possible route with the HTTP Method, route name, the required request body that needs to be fulfilled if needed, and an explanation of what the route does.

### Sample Route
```markdown
[HTTP Method] "/routeName"

req.body 
{
 "uuid": "sampleUuid",
 "clubName": "sampleClubName",
 "year": "sampleYear"
}
```

---

### Auth Routes
- **OAuth2 Route** 
```markdown
GET /oauth2
```
Redirects the user to Google login, using a link that is generated using the oAuth2client.generateAuthUrl().

- **oAuth2callback**
```markdown
GET /oauth2callback
```
After the user logs in using Google's oAuth, we receive a verified token and set the oAuth2 client with that token. We receive the user's data from Google. If the user is a new user, we add them to the main user sheet, then we create a cookie called "user_data" that contains the user information.

---

### Club Data Routes 
- #### getClubData
```markdown
GET /getClubData/:clubName/:year
```
Replace the params (:clubName and :year) with the club name and the year. Retrieves the club data of the specified club in the clubName param and the year of that club. The route will search through the metadata sheet of the specified year and return data of the club.

- #### getClubMembers
```markdown
GET /getClubMembers/:clubName/:year/:uuid
```
Provide clubName, year, uuid in the request link. The response will be an array of objects containing the info of the member.

- #### getClubMeta
```markdown
GET /getAllClubMeta/:uuid/:year
```
Provide uuid and year in the request link. Will provide an array of objects containing the information the meta data of the club.

---

### Update Attendance
```markdown
PATCH /updateAttendance
```
Request Body (Sample)
```
{
    "year": "2024-2025",
    "clubName": "3D Printing Club",
    "uuid": "117630357841785777342"
}
```
Update attendance for the specified club and year.

---

### Add/Delete club Meeting
- **Add Club Meeting**
```markdown
POST /addClubMeeting
```
Request Body (Sample)
```
{
    "year": "2024-2025",
    "clubName": "3D Printing Club",
    "nextMeeting": "1/2000/2025",
    "uuid": "113380945040354412648"
}
```
Add a club meeting for the specified club and year.

- **Delete Club Meeting**
```markdown
POST /deleteClubMeeting
```
Request Body (Sample)
```
{
    "year": "2024-2025",
    "clubName": "3D Printing Club",
    "uuid": "113380945040354412648"
}
```
Delete a club meeting for the specified club and year.

---

### Club Image
Show attendance photo.

## [Scripts](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts)
The Scripts can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts). This script is used to create the club folders and all the sheets and folders that are needed to run the project.
