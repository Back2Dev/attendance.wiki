# Adding Authentication

1. Login in with an google email account either your own or one with back2bikes
2. Go to this support page https://support.google.com/cloud/answer/6158849?hl=en
3. Click on the link on step 1 to go to google cloud platform console.
4. Create a project by clicking on the project selector and clicking new project or select a project that has already been made
5. If you are creating a new project enter the project name and click create project.
6. Select the project with the project finder by clicking on the recent tab.
7. Click on the credentials and click create credentials
8. When creating the credentials if you want users only in back2bikes to be able to login click internal if it caters to outside users click external

## Configure Consent Screen
1. Click on the configure consent screen to enter the details for configuring what will appear when the login button is clicked.
2. Enter the name of the application you are creating the credentials for, its optional to add a logo
3. Enter an email for the user support, this can be the email you are currently using to configure the consent screen
4. Add a domain or domain names in the authorise domain section so it can pre registered if the app needs to go through verification
5. Add a email to the developer contact information field, this is required so that google can send any messages, if there are changes to the project.
6. Skip adding test users to the project and click save and continue
7. Check all details are correct on the summary page and click continue

## Creating a client id
1. Once you clicked on the + credentials button, click on the create client oauth button
2. when you get to the create client id page you can pick the type of application
3. Once you have selected the type of application you are using, enter the name of your oauth client. This name will only show up in the database.
4. Enter the Authorised javascript origins these will deal with the requests from the browser. Just put the url with an http only
5. Enter the Authorised redirect urls these will deal with the requests from the server. Make sure to write them as http://localhost/oauth/google
6. Click create and if there are no errors you will get a pop up with the client id and secret and copy these to the dev.settings file.
7. Delete the meteor_accounts_loginService configuration and restart the database.
