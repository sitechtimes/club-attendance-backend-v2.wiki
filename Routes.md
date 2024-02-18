
# Table Of Contents
- [Route](#route)
    - [Sample Route](#sample-route)
    - [Auth](#Auth-Routes)
    - [Club Data](#club-data-Routes)
    - [Update Attendance](#update-attendance)
    - [Add/Delete Club Meeting](#adddelete-club-Meeting)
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

Response (Sample)
```
{
    "clubName": "Anime Club",
    "clubAdivsor": "Callahan",
    "clubAdvisorEmail": "Advisor Email",
    "clubPresident": "Marcus Yuen",
    "clubPresidentEmail": "President Email",
    "nextMeeting": "1/2000/2025",
    "room": "317"
}
```

- #### getClubMembers
```markdown
GET /getClubMembers/:clubName/:year/:uuid
```
Provide clubName, year, uuid in the request link. The response will be an array of objects containing the info of the member.

Response (Sample)
```
[
    {
        "UID": "117630357841785777342",
        "First Name": "JaezRR",
        "Last Name": "",
        "Email": "edwinzhou1234567@gmail.com",
        "Position": "Member",
        "Grade": "",
        "Official Class": "",
        "# of Attendances": "3"
    },
 ...
]
```
- #### getClubMeta
```markdown
GET /getAllClubMeta/:uuid/:year
```
Provide uuid and year in the request link. Will provide an array of objects containing the information the meta data of the club.

Respone (Sample)
```
[
    {
        "Club Name": "3D Printing Club",
        "Advisor Email": "Advisor Email",
        "Club Advisor": "Buro",
        "President Email": "President Email",
        "Club President": "Benjamin Cavallaro & Elizabeth Superfin ",
        "Next Meeting": "1/2000/2025",
        "Room": "237",
        "QR Code": "1okGoCJyjnpqvocp4joLf_CM4mkosXPqQ",
        "Club Folder ID": "1DQz6Z5hA_9Ioke5USAmxt3HDynkqmoij",
        "Club Spreadsheet": "1LQkfJo_80LuXlp_n3KR1hTPY3kb3uRxP_YwN3a6bN8Y",
        "Club Photo Folder ID": "1jSRlKXZZCeR2qRUFnL3K41H0xBm8cYzD",
        "Club Code": "0f5971d0-fc2a-4705-84ce-7ae186d14fce"
    },
 ...
]
```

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
- #### Show Attendance Photos
```
GET /showAttendancePhotos
```
**This route needs to be reconfigured do not use**
Uses ClubName and Year to retrieve the attendance photo (more like profile photo of the club) 

- #### Upload Image
```
POST /uploadImage
``` 
Send the data as a 'form-data' and the key-value should be 'image'

Request (Sample in JS)
```
let formdata = new FormData();

formdata.append("year", "2023-2024");
formdata.append("clubName", "Art Club");
formdata.append("uuid", "113380945040354412648");
formdata.append("image", fileInput.files[0], "postman-cloud:///1eeb484d-d8b2-42f0-94cb-215435d89a81"); //key-value is image and it contains the image file 
```
Disclaimer: for formdata.append("image", fileInput.files[0], "postman-cloud:///1eeb484d-d8b2-42f0-94cb-215435d89a81"); 'fileInput.files[0]' may not be necessary, this is postman code, so just the key-value and the image file may be all that is needed

---

## [Scripts](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts)
The Scripts can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts). This script is used to create the club folders and all the sheets and folders that are needed to run the project.
