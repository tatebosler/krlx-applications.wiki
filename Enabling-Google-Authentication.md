The KRLX application system uses Google accounts for login, specifically those on the Carleton domain. Follow these instructions to set up your instance to sign in.

1. Go to <https://console.developers.google.com> and sign in.
2. Click "Select a project" (top right), and choose "Create a project" from the dropdown menu.
3. Follow the prompts to create a new project.
4. Open the sidebar and choose "API Manager".
5. Under "Social APIs", click "Google+ API", then "Enable".
6. Now on the left, click "Credentials".
7. Click on the "Create credentials" dropdown, then **"OAuth Client ID"**.
8. Choose "Web application" and give it a name.
9. Enter `http://localhost:3000` for "Authorized JavaScript Origins", and `http://localhost:3000/_oauth/google` for "Authorized Redirect URIs".
10. Click Save.
11. Copy your client ID and secret into this database command:
```
db.meteor_accounts_loginServiceConfiguration.upsert({service: "google"}, {
  "clientId" : "YOUR_CLIENT_ID",
  "secret" : "YOUR_SECRET",
  "loginStyle" : "popup"
});
 ```
Then run the above database command in your terminal, after connecting to `meteor mongo`. Congratulations, you are now connected to Google for authentication and your app should be ready to roll.