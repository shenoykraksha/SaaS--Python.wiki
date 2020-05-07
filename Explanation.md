## Project Description: Exercise using Software as a Service: Python Google Cloud Vision sample for Google App Engine Flexible Environment for Label Detection


* **Step 1:** Sign in to Cloud Console and create a new project. Remember the project ID, a unique name across all Google Cloud projects, as it will be referred to later in this codelab as PROJECT_ID.

* **Step 2:** Then activate Google Cloud Shell, Once connected to Cloud Shell, you should see that you are already authenticated and that the project is already set to your PROJECT_ID.

* **Step 3:** Run the following command in Cloud Shell to confirm that you are authenticated: 

  gcloud auth list // displays the active credentialed account

  gcloud config list project // displays the project ID

* **Step 4:** Next step is to confirm python environment as this codelab requires you to use the Python language.

* **Step 5:** Then we need to enable vision API either from cloud console or cloud shell. 

  From the Cloud Console, go to API Manager and select, "Library."

  <img width="642" alt="Screen Shot 2020-05-06 at 9 33 35 AM" src="https://user-images.githubusercontent.com/49818828/81203460-d629c600-8f7c-11ea-8585-321828b00e11.png">

  In the search bar, start typing, "vision," then select Vision API when it appears. It may look something like 
  this as you're typing:
   
  <img width="621" alt="Screen Shot 2020-05-06 at 9 33 50 AM" src="https://user-images.githubusercontent.com/49818828/81203632-06716480-8f7d-11ea-8190-32f9da2f4556.png">

  Select the Cloud Vision API to get the dialog you see below, then click the "Enable" button:

  <img width="620" alt="Screen Shot 2020-05-06 at 9 34 00 AM" src="https://user-images.githubusercontent.com/49818828/81203764-2ef95e80-8f7d-11ea-8178-21c664488dad.png">

* **Step 6:** Then we have to authorize API requests. For this, we can use gcloud commands in cloud shells. First 
  you will set an environment variable with your PROJECT_ID which you will use throughout this codelab:
  
  $ export PROJECT_ID=$(gcloud config get-value core/project)

  Next, you will create a new service account to access the Vision API by using:

  $ gcloud iam service-accounts create my-vision-sa \
  --display-name "my vision service account"

  Next, you will create the private key credentials that your Python code will use to log in as your new service 
  account. Create these credentials and save it as JSON file ~/key.json by using the following command:

  $ gcloud iam service-accounts keys create ~/key.json \
  --iam-account my-vision-sa@${PROJECT_ID}.iam.gserviceaccount.com

* **Step 7:** Next, install the Cloud Vision client library for Python. If you're using a local development 
  environment, install/update the client library (including pip itself if necessary) with this command:

  $ pip3 install -U pip google-cloud-vision

  After it installs, you can import it by the following command.

  $ python3 -c "import google.cloud.vision"

* **Step 8:** Next to perform label detection, To do this, we wrote a Python file in the IPython session as main.py in our folder and run it normally. First we uploaded a photo from client-side, on submitting the photo we made a post request to the function upload_photo. In this function, we converted the photo into bitmap. We have used google vision library for implementing label detection functionality. First Created a Cloud Vision client and then used it to detect labels for our image. Multiple labels got detected and we made dictionaries of labels and value and made an array of the dictionary. Then constructed the new entity using the key. Then set the dictionary values for entity keys blob_name, storage_public_url, timestamp, and description. Used the Cloud Datastore client to fetch information from Datastore about each photo. 

## References :
   [Vision API with Python](https://codelabs.developers.google.com/codelabs/cloud-vision-api-python/index.html?index=..%2F..index#0)


 





