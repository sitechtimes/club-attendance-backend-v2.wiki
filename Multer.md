neccessary for requests that are going to be form-data, this is mainly for uploading files such as image and csv files

currently setup to accept files that are a maximum of 200kb, this can be increased, but everything is setup to be stored in memory so probably don't make it too big

to configure a upload location use 'dest' or 'storage' 
```
const upload = multer({ dest: 'uploads/' })
```
for dest the folder 'uploads/' must be present in the project, idk how storage works so look at the docs [here](https://github.com/expressjs/multer)