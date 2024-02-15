> # Table Of Contents
- Auth
- Club Data

## [Route](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)
Routes are used to allow for the frontend to communicate with the backend 

All routes can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)

Each request from the frontend must match the HTTP Method and must provide the request body (request body will change depending on the route and will be provided for each route below)
More in-depth explanation of HTTP Method can be found [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

Below is a sample route, and every other possible route with the HTTP Method, route name, the required request body that needs to be fulfilled if needed, and an explanation of what the route does.

## Sample Route
***
``` 
[HTTP Method] "/routeName"

req.body 
{
 "uuid": "sampleUuid"
 "clubName: "sampleClubName"
 "year": "sampleYear"
}
```
***

Auth Routes
-
### **OAuth2 Route** 
```
GET /oauth2
```
Redirects the user to google login, using a link that is generated using the oAuth2client.generateAuthUrl()

### **oAuth2callback**

```
GET /oauth2callback
```
After the user logins using googles oAuth we receive a verified token and set the oAuth2 client with that token. We receive the users data from google, if the user is a new user we add it to the main user sheet, then we create a cookie called "user_data" that contains the info below: 
```
{
  uid: string,
  firstName: string,
  lastName: string,
  email: string,
  picture: userInfo.data.picture, //uhhhhhhhh
  role: string,
  osis: string,
  grade: string,
  isAuthenicated: true,
  ClubData: object,      
}
```
***

Club Data Routes 
---
### **getClubData**
```
GET /getClubData/:clubName/:year
```
Replace the params (:clubName and :year) with the club name and the year 

Sample Request Route
```
GET /getClubData/3D Printing Club/2024-2025
```
Retrieves the club data of the specified club in the clubName param and the year of that club. The route will search through the metadata sheet of the spceified year and return data of the club as below:
```
{
  clubName: string,
  clubAdivsor: string,
  clubAdvisorEmail: string,
  clubPresident: string,
  clubPresidentEmail: string,
  nextMeeting: string,
  room: string,
};
```
If the club is not found the route will return the response of Status 404 and "Club not found!"

### **getClubMembers**
```
GET /getClubMembers/:clubName/:year/:uuid
```
Provide clubName, year, uuid in the request link

The response will be an array of objects containing the info of the member as shown below:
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
    {
        "UID": "105573863044700880358",
        "First Name": "Benjamin",
        "Last Name": "Cavallaro",
        "Email": "benjamin.cavallaro6@gmail.com",
        "Position": "Member",
        "Grade": "",
        "Official Class": "",
        "# of Attendances": "2"
    }
]
```
If their are no members in the club this route will return an empty array

### **getClubMeta**
```
GET /getAllClubMeta/:uuid/:year
```
Provide uuid and year in the request link

Will provide an array of objects containing the information the meta data of the club as shown below: 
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
    {
        "Club Name": "Albanian Heritage Club",
        "Advisor Email": "Advisor Email",
        "Club Advisor": " Morra",
        "President Email": "President Email",
        "Club President": "Parid Kazazi",
        "Next Meeting": "Next Meeting",
        "Room": "337",
        "QR Code": "1XvNL6pqrcEIn1xZ7GJ9PKGNw_dPzBckP",
        "Club Folder ID": "1J7UeoB8BjfoAPH8c_-563BPBrOhddICT",
        "Club Spreadsheet": "1Y9vEAc3Bt7WVZ2xixEeBNlfRB-MpSLqTjAj3_pEnWDA",
        "Club Photo Folder ID": "1mjPpjnhDeLp73NZ5A1cg7zpumfjBXNVx",
        "Club Code": "b8b53ebd-ca60-4dcf-83ca-335053617e1f"
    }
]
```
--- 

### **Update Attendance**
---
```
PATCH /updateAttendance
```
req.body
```
{
    "year": string,
    "clubName": string,
    "uuid": string
}
```
This route will create a new attendance sheet for the specified club of specified year if a sheet for that day doesn't already exist, it will take a uuid to check and verify that the user actually exists. If the user doesn't exist the message "User not found!" will be returned. Else it will either add the user as a new member or update their existing attendance. 

---

### **Add/Delete club Meeting**
---
**Add Club Meeting**
```
POST /addClubMeeting
```
req.body
```
{
    "year": string,
    "clubName": string,
    "nextMeeting": string,
    "uuid": string
}
```
**Delete Club Meeting**
```
POST /deleteClubMeeting
```
req.body
```
{
    "year": string,
    "clubName": string,
    "uuid": string
}
```

---
### **Club Image**
---

** Show attendance photo **





## [Scripts](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts)
The Scripts can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts). This script is used to create the club folders and all the sheets and folders that are needed to run the project.