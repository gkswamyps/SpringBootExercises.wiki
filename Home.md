# Welcome to the SpringBootExercises wiki!
## Restful-Webservices
### Uploading a File using Webservice. Store the file and metaData of File in FileSystem
* Steps to Use this application.
1. Download the source code, pom.xml into workspace
2. run mvn spring-boot:run
3. After the application started successfully, open this url http://localhost:8090/swagger-ui.html
4. click on utility-svc-controller.
5. click on POST /uploadFile/{uploadedUserName} link
6. Give username in uploadedUserName, upload the file from desktop and click on Try it out.
7. Http Status code 200 will show success.  
8. Response is Json String containing meta data of the file.
9.  Uploaded file is  currrently stored in File system  and the path of store is configurable. Path is mentioned in application.properties. File.Store.Path = /MyProjects/Files/
10. Upload File's metaData is currently stored in  File system  and the path of store is configurable. Path is mentioned in application.properties
FileMetaData.Store.Path = /MyProjects/FileMetaData/
