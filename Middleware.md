# [Overview of Middlewares](https://github.com/sitechtimes/club-attendance-backend-v2/tree/b0e15fc6b8d79abc1f2856e8ac43b775edce6e15/src/middleware)
Middleware functions are functions that have access to the [request object](https://expressjs.com/en/4x/api.html#req) (req), the [response object](https://expressjs.com/en/4x/api.html#res) (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

Execute any code.
Make changes to the request and the response objects.
End the request-response cycle.
Call the next middleware function in the stack.
If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.

## Content 
- [Images](#images)
  - [Upload Images]
- [Attendance](#attendance)
  - [Update Attendance]
- [Club Data](#get-club-data)

## [Images](https://github.com/sitechtimes/club-attendance-backend-v2/blob/b0e15fc6b8d79abc1f2856e8ac43b775edce6e15/src/middleware/user/uploadImage.ts)
Used to upload image files. To test with postman requests must be sent as FormData

### Upload Image
```
POST /uploadImage
```

Example: 

(need image)

once the image is upload, it can found within the 'Club Image' of the ClubAttendance google drive where an admin will need to approve of the photo.

### Get Unapproved Images
```
GET /getUnapprovedImages
```

This retrieves all unapproved images and returns as an array. This only requires the uuid which will be check with to ensure that the user is an admin and has the required authorities to approve images 

Examples: 

Request:
```
{
    "uuid": "113383945040353412348"
}
``` 

Response: 
```
{
        "webViewLink": "https://drive.google.com/file/d/1IwqcaxjDX1SDN1jZm7dlj7WM-nHsGII1/view?usp=drivesdk",
        "id": "1IwqcaxjDX1SDN1jZm7dlj7WM-nHsGII1",
        "name": "Art club"
    },
```

The response returns the 'id' of the image, the 'name' of the image, and the 'webViewLink'. This link can be used to display the image on the frontend. 

## [Attendance](https://github.com/sitechtimes/club-attendance-backend-v2/blob/b0e15fc6b8d79abc1f2856e8ac43b775edce6e15/src/middleware/club/attendance.ts)
This is a collection of functions that are used to update club attendance

### Update Attendance 
```
POST /updateAttendance
```
Collects data about the user to update their club attendance for the day.

Update Attendance
PATCH /updateAttendance
Request Body Format
```
interface attendanceData {
  club_name: string;
  uuid: string;
  first_name: string;
  last_name: string;
  email: string;
  position: string;
  grade: number;
  off_class: string;
  num_attendance: number;
}
```
Sample Request
```
{
  "club_name": "3D Printing Club",
  "uuid": "116007774216187700433",
  "first_name": "First_name",
  "last_name": "Last_name",
  "email": "test123@gmail.com",
  "position": "admin",
  "grade": 12,
  "off_class": "12g",
  "num_attendance": 2
}
```
Make sure the UUID is a valid UID string from the User Attendance Sheet

## [Club Data](https://github.com/sitechtimes/club-attendance-backend-v2/blob/b0e15fc6b8d79abc1f2856e8ac43b775edce6e15/src/middleware/club/clubData.ts) 
This a collection of functions that are used to retrieve and change existing club data. All (uhhh somethign else idk) 

### Get Club Data 

``` 
GET /getClubData/:clubName/:year
```

This route requires 2 parameters. One value for 'clubName' and one value for 'year'. 

Sample fetch request: 

```
http://localhost:3000/3D Printing Club/2023-2024
```

Below is the format of the response: 
```
export interface clubData {
  clubName: string;
  clubAdivsor: string;
  clubPresident: string;
  frequency: string;
  day: string;
  room: string;
  advisorEmail: string;
  presidentEmail: string;
  nextMeeting: string;
}
```
