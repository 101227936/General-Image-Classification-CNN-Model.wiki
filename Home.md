1. Visit to the General Image Classification System
 
   Open the Google Chrome browser and type the localhost/ICS/ and press “Enter” key. Once it is successful, you will move to the landing page of the web application when you first visit to our web application. Click the “Get Started” or “Sign in/Sign up” button to our login page.
   * Make sure you have followed and finish all the installation in GitHub README.
   * The name “ICS” should be the same as you are naming them in GitHub README.
2. Login
 
   This is the login page of the web application. Register an account by using your own email address or your Google account before using the web application if you are first-time user or Login with your own email if you already registered as the web application user or sign in with your personal google account.

   I.	First time user

   a.	Sign up with email
             
   •	Enter the email address and click the “NEXT” button.

   •	Enter your username and password (Password at least 6 characters).

   •	Click the “SAVE” button

   b.	Sign up with Google
  
   •	Choose one of your Google accounts.

   II.	Existing user

   a.	Sign in with email
             
   •	Enter the email address and click the “Next” button.

   •	Enter your password.

   •	Click the “SIGN IN” button

   b.	Sign in with Google
  
   •	Choose one of your Google accounts.


 
   If you login or register successfully, you will be redirected to the home page of the web application. The home page has a header, a footer and two functions which are “Model Training” and “Load Model”. 


3. Navigation Bar Feature

   I.	Home
 
 
   •	Click the “Home” button, you will be redirect to the home page of the web application.

   II.	Overview
 
 
   •	Click the “Overview” button, you can see all the pre-trained model with its performance.

4. Model Training

   I.	Add Class
 
   Once you click the “Model Training” button at the home page, you will go to the training page. Click the “Add Class” button and redirect to the file upload page.
 
 
   •	Upload the files
 
   •	You can preview your uploaded files at the right size. 

   •	Click the “Upload” button to upload the files.

   * You can change the class name that you want by clicking it here or later.
   * Only 20 – 150 files accepted for one class.
   * The size of a single file cannot more than 200MB. 
   * Uploaded file type either IMAGE file (.jpg, .jpeg, .png) or NIFTI file (.nii) only.

   II.	Train Model
 
   •	You can view all the files in each of the class. 

   •	Select one of the pre-trained models, set the number of epoch and batch-size.

   •	Click the “Train Model” button to train the model.  

   * At least 2 class needed before train the model.
   * You can change the class name that you want by clicking it here and wont able to change the class name after model training.

 
   Once the model training successful, your will redirect to image predict page of the web application. The image predict page allow you to view the model summary, upload the file to do the prediction, download the model including all the model summary as a zip file, and save the model summary and information when you do the model training which include the pre-trained model, the number of the epoch and batch-size that you use.

5. Image Predict
   I.	View the Model Summary
 
   You can view the model summary at the right-hand side of the page by click the “+” button which include Metadata, Classification Report, the graph of 
Training and Validation Accuracy & Loss, ROC Curve, and Confusion Matrix.

   II.	Upload File
               
   •	Select a file that you want to do the prediction.

         
   •	Click the “Predict Image” button to do the prediction 
   •	Result will display at the middle of the page.

   * The size of a single file cannot more than 200MB. 
   * Uploaded file type either IMAGE file (.jpg, .jpeg, .png) or NIFTI file (.nii) only.

   III.	Export model
          
   •	Click the “Export Model” button to download the model. 
   Once you download the model zip file, you can directly upload your model file to our web application to do the image prediction without train the model by using the same classes, number of the files in the class, the pre-trained model, and the number of epoch and batch-size again in the future.

   IV.	Save Record
            
   •	Click the “Save Record” button to save your model summary and information when you do the model training which is the pre-trained model, the number of the epoch and batch-size that you use.
Once you save the record, you can view all the saved result in the “User Profile” page.

   * You might lose all the unsaved model summary and predict result if you do not save them when you try to upload your own model.
6. Load Model
   Once you click the “Load Model” button at the home page, you will go to the load model page as shown as below.
 
 
   •	Select the downloaded zip file from our web application.
 
   •	Click the “Load Model” button to upload the model.
 
   Once the model uploaded successful, your will redirect to image predict page of the web application. The image predict page allow you to view the model summary, upload the file to do the prediction, and save the model summary and information when you do the model training before which include the pre-trained model, the number of the epoch and batch-size that you use.
   * All the functions that provided here is same with the Section 5: Image Predict part. Please refer to the Section 5 if you cannot remember the functionality.









7. User Account
 
 
 

   •	Click the “My Account” button from the right-hand side of the navigation bar, you can see your account information.
   •	You are allowed to update your information which is username, profile image, email and password.
   •	You can see all your model prediction result if you have saved the result after model training. (Right hand side).

   * Image Uniform Resource Locator (URL) must be correct
   * Changing email and password require you has recently signed in.

8. Logout
 
 
   •	Click the “Logout” button from the right-hand side of the navigation bar.
   •	Click the “Yes” button to logout.
   * If you don’t logout your account, it will always login to the web application. Other user who uses the same computer and browser with you can directly enter to your account. 



