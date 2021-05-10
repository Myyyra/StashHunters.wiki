To get started, you should create a Firebase Realtime Database (https://firebase.google.com/) and then activate the Storage for saving images and Authentication. Log in and choose "Go to the console" and start a new project:

1. Give your project a name.

2. You don't need Google Analytics for your project (unchoose with slider) and you can add them later if you change your mind.

3. After creating your project, add an app to your project. StashHunters is made with React Native, so choose a Web app (instead of Android or iOS). 

![Instructions for creating a project in Firebase.](https://github.com/Myyyra/StashHunters/blob/master/App/wiki_assets/firebase_instr_1.png) 

4. Register your app. You don't need Firebase hosting.

5. Next you can get the Firebase config information that you will need. You should keep this information secret and not publish them in public repository. We used them as environmental variables and put the ".env"- file. Remember to add the .env- file to your gitignore-file! More info about this later in the instructions. You can find the config information in the project settings anytime you want.

![Example of Firebase config information.](https://github.com/Myyyra/StashHunters/blob/master/App/wiki_assets/firebase_instr_2.png)


6. Activate storage as well. Choose location where you want your storage to be. Storage "address" (STORAGE_BUCKET) is already in the Firebase config information. Activate Authentication as well and choose authentication method(s), for example, enabling "Email/Password".

7. Now, your Firebase is set up! Remember to adjust the database and storage safety rules according to your needs. Check the official documentation: https://firebase.google.com/docs/database/security

**Next:**

8.  Fork the StashHunters project to your computer:
```git clone https://github.com/Myyyra/StashHunters.git```

9. Navigate to the App-folder:
```cd .\App\```

10.  Install project dependencies with 'yarn install'.

11. Create .env- file to the App/- root. It should have this information:

```API_KEY="YOUR_API_KEY_HERE"
AUTH_DOMAIN="YOUR_AUTH_DOMAIN_HERE"
DATABASE_URL="YOUR_URL_HERE"
PROJECT_ID="YOUR_ID_HERE"
STORAGE_BUCKET="YOUR_BUCKET_HERE"
MESSAGE_SENDER_ID="YOUR_MESSAGE_SENDER_ID_HERE"
APP_ID="YOUR_APP_ID_HERE"
```

12.  Now, your version of StashHunters- app should have a connection to your database and storage.
**Happy coding! :)**