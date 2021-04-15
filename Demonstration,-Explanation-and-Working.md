# Google Cloud Platform 

* Create a project in Google Cloud Console.

* Give a project name ; Go to App Engine and Create an application as shown below

![image](https://user-images.githubusercontent.com/79665183/114827283-55bf3800-9d7d-11eb-8c3f-8ebd70ffca29.png)

* Select language as java; Standard and click on next 

![image](https://user-images.githubusercontent.com/79665183/114827860-0b8a8680-9d7e-11eb-8a4f-92ae8dbc1587.png)

* From APIs and Services choose **Cloud Vision API** and enable it

![image](https://user-images.githubusercontent.com/79665183/114828090-586e5d00-9d7e-11eb-8e4f-1a91466cb10c.png)

* From Service Account Create a service

![image](https://user-images.githubusercontent.com/79665183/114828594-f6622780-9d7e-11eb-9f08-1a6d4129fcb4.png)

* From APIs & Services go to Credentials and Create credentials

![image](https://user-images.githubusercontent.com/79665183/114828915-5062ed00-9d7f-11eb-86af-215e14c86e9b.png)

![image](https://user-images.githubusercontent.com/79665183/114829007-6a9ccb00-9d7f-11eb-8cbb-5c9dfdd831de.png)


# Eclipse IDE

* From GAE in Eclipse, Create a GAE Standard Java Project 

![image](https://user-images.githubusercontent.com/79665183/114832631-8b671f80-9d83-11eb-81ed-9b52dafe418f.png)

* Create it as a Maven Project and choose Cloud Vision as your Cloud Client library

![image](https://user-images.githubusercontent.com/79665183/114833457-750d9380-9d84-11eb-83b5-d60829b68863.png)
Add necessary dependencies in pom.xml file. In this google-cloud-vision - artifact is necessary for detecting labels.

# Code Synopsis 

index.jsp - Allows us to upload an image.

Upload.java - It is a servlet that gets the request. After receiving the request, the image is converted to blobbytes. BLOB allows us to manage the creation and serving of large, immutable blobs to users. After that it is processed in the method getImageLabels() in order to to fetch the image labels by using the Google CV api. The fetched label results are then redirected to the view using labels.jsp

BlobstoreService -

com.google.appengine.api.blobstore BLOB - Binary Large OBject.BLOB is a collection of binary data that is stored as a single entity.

https://cloud.google.com/appengine/docs/standard/java/javadoc/com/google/appengine/api/blobstore/BlobstoreService

Send feedback AnnotateImageRequest - This API requests for performing Google Cloud Vision API tasks over a user-provided image, with user-requested features, and with context information.

https://cloud.google.com/vision/docs/reference/rest/v1/AnnotateImageRequest


# Deployment to GCP

![image](https://user-images.githubusercontent.com/79665183/114834051-0da41380-9d85-11eb-9ed2-467d52f27ed9.png)






