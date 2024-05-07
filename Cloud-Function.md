`// Function to retrieve playlist`

`exports.getPlaylist = functions.https.onRequest(async (request, response) => {`
 
 `const storageBucket = admin.storage().bucket();`
  
`const prefix = "testPlaylist/";`
  
`const fileList = [];`

  
`// List files in the specified folder`
  
`const options = {`
    
`prefix: prefix,`
  
`};`
  
`const [files] = await storageBucket.getFiles(options);`
  
`files.forEach((file) => {`
    
`// Get just the file name, not the full path`
    
`const fileName = file.name.replace(prefix, "");`
    
`fileList.push(fileName);`
  
`});`

  
`response.json(fileList);`

`});`

The purpose of the cloud function is to retrieve a list of filenames, in our case .mp4 files, from a specified directory within our Firebase Storage bucket. 

***

## **Functionality Breakdown**
### **Initialization:**
**'storageBucket':** Initializes a reference to the default Firebase Storage bucket.

**'prefix':** A string that specifies the folder path in the storage bucket from which files are to be listed. In this case, it's set to **"testPlaylist/"**, indicating that the function will look for files in the testPlaylist directory.

### **File Listing:**

**'options':** An object that includes the **'prefix'** to specify the path in the bucket.

**'getFiles(options)':** This method retrieves a list of files from the storage bucket that match the given options. It returns an array, where the first element contains the list of file objects.

The **'forEach'** loop processes each file object, extracting just the file name (excluding the directory path) and adding it to the **'fileList'** array.

### **Response:**

**'response.json(fileList)':** Sends the list of filenames back to the user as a JSON response. This list can be used by the user application to display the available files or manage further interactions.

