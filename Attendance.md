## [Route](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)
Routes allow for the frontend to send data to the back and complete specific tasks 

```
router.get("/oauth2", oauth2);
```

^ This route has a get header, the endpoint is /oauth2, and runs the middleware 'oauth2'

All routes can be found [here](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/routes/index.ts)

Other possible headers 
- GET (Used to receive data)
- POST (Received data from the frontend to change data in the backend) 
- PUT (Also used to change data) 
- PATCH (Applies partial modifications to resources)
- DELETE (Deletes specified resources)

More in-depth explanation of HTTP Headers can be found [Here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

## [Scripts](https://github.com/sitechtimes/club-attendance-backend-v2/blob/4658f5e781dc1869fc411f90810d8eb3d0733690/src/middleware/scripts/drive.ts)
The scripts are used to create the setup of the project every year, the script needs to be run to create the new clubs each year in addition it creates the qr codes and the sheet and the folder that contains the profile picture of each club.