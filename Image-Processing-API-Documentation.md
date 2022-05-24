# 1. Introduction
### Image processing API takes the image given by the user and performs the following operations on the image
 
> * Flip horizontal and vertical
> * Rotate +/- n degrees
> * Convert to fixed grayscale
> * Convert to a user-specified grayscale
> * Saturate / desaturate
> * Resize (x, y)
> * Resize percentage
> * Generate a thumbnail
> * Rotate left
> * Rotate right

***

# 2. Architecture Used: 
### Client Server Architecture. This architecture has 2 client-server communications
![](https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/postcall1.jpg)
### In the first POST call client sends the image uploaded by the user to the server. The server saves the file with the GUID filename and sends the GUID file name back to the client.

![](https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/postcall2.jpg)
### In the second POST call, the client sends the combination of operations that needs to be performed on the image in JSON format. The POST request is received by the controller. The controller sends the filters to processor. The “ImageSharp” API is used to transform the image. The processor transforms the image and saves it. The controller then sends the image back to the client in base64 string format.

***

# 3.	Solution
i.	User uploads an image (any type of image can be uploaded). The POST request will be sent to the server with the uploaded image
ii.	Server saves the image in its local directory with GUID file name and returns the file name as the response.
iii.	User then sends a request to the server with the combinations of operations to be performed on the image.
iv.	Server performs the operations and sends the base64 format of an image as a response. 

**GUID:**
![](https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/guid.png)

* A GUID (globally unique identifier) is a 128-bit text string that represents an identification (File name in this case).
* File name of the image is converted to GUID for handling security on the server side.
* It will be tough for any middleman to guess GUID filename and to search the file on the server side!!

**Base64:**
* Base64 is an encoding algorithm that converts any characters, binary data, and even images or sound files into a readable string
* The string can be saved or transported over the network without data loss.
* By including image data within an HTML document, the browser doesn't need to make an additional web request to fetch the file, since the image is already embedded in the HTML document.
* Reason for using Base 64: Initially I faced a problem to render an image to display it in the webpage using the absolute URL. So, I have used base64 representation of the image.

***
# 4.	Clients
## i.	**POSTMAN **helps developers to test the API
![](https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/postman1.png)
POST URL: https://localhost:44382/Upload/UploadFile 
The first POST call will send the image to the server.

> var imageUpload = {
>                 "url": "https://localhost:44382/Upload/UploadFile",
>                 "method": "POST",
>                 "timeout": 0,
>                 "processData": false,
>                 "mimeType": "multipart/form-data",
>                 "contentType": false,
>                 "data": form
>             };

https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/postman2.png

POST URL: https://localhost:44382/image
The second POST call sends the combination of operations as a JSON object. The first key should be filename (The name of the GUID file that was returned in the first POST call). 
Parameters for AJAX call:
> var filters = {
>                 "url": "https://localhost:44382/image",
>                 "method": "POST",
>                 "timeout": 0,
>                 "headers": {
>                     "Content-Type": "application/json"
>                 },
>                 "data": GetJson(),
>             };
**JSON KEYS to perform operations:**
https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/jsonkeys.JPG

## ii.	**Web Application** was developed for the anonymous customers to use the API
https://github.com/RamyaAnupoju/Image_Processing_API/blob/main/wiki_images/webapp.png

* The user can upload the image by clicking on Choose File button. The webapp displays the image as soon as the user uploads.
* Supports both individual filters and combination of filters.
* Apply all changes buttons will apply the combination of filters selected by the user.
* Buttons that are at the end of each row are individual filters. 
* User can eighter apply single filter to the image or can select multiple operations to perform on an image. The final image will be displayed on the webapp.

***

# 5.	Future Work:
* Background job can be added on the server side, which cleans up the saved images periodically.
* Validations on the image can be improved (like accepting only supporting file extensions).
* Both image upload and filters can be performed in a single POST call.
* Client should be able to download the image

***

# 6.	Cloud Hosting:

* This application was designed to be cloud hosted. 
* As the operations are being performed on the image that was already saved in the server, interaction with the local directories is not needed!!

**One way of cloud-hosting:**
* Application can be deployed into the docker and can be uploaded to Amazon EC2. 