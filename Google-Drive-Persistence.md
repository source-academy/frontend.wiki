# User interface and flow

The first time the user opens the popover, this is shown:

![image](https://user-images.githubusercontent.com/235432/85611500-98970e80-b68a-11ea-95ff-d901ec207c69.png)

**Open** shows the Google Drive Picker. The user can select a file to open in the workspace, overwriting the previous contents of the workspace.

**Save as** shows the Google Drive Picker twice&mdash;once to let the user pick a folder, and then once to let the user pick a file to overwrite. The UX here is not great, but we are constrained by the Picker, which is designed as a file open dialog, not as a save-as dialog.

If the user is not logged in, clicking either of the buttons will start the log-in process.

When a file is open, the popover label changes to show the filename, and the **Save** button is enabled: 

![image](https://user-images.githubusercontent.com/235432/85612449-78b41a80-b68b-11ea-9160-ec0ce9742097.png)

---

# Obtaining the API keys from the Google API Console

1. Go to the [API Console](https://console.developers.google.com/).
1. You can create a new project, or use an existing project. The project name does not matter.
1. To obtain `REACT_APP_GOOGLE_APP_ID`, open IAM &amp; Admin → Settings and look for the project number.

   ![image](https://user-images.githubusercontent.com/235432/85613164-2de6d280-b68c-11ea-8aca-7ade28f930f5.png)
1. Go to APIs &amp; Services → Library. Search for the Google Drive API and Google Picker API, and enable them.
1. Next, set up the OAuth consent screen. Go to APIs &amp; Services → OAuth consent screen. Fill in the details as requested. (You may need to first click on **Edit app**).

   Add the `https://www.googleapis.com/auth/drive.file` OAuth scope.
1. Next, generate OAuth credentials. Go to APIs &amp; Services → Credentials. Click **Create credentials**, and select **OAuth client ID**.

   For the application type, select **Web application**.

   Under **Authorized JavaScript origins**, specify the origin(s) as appropriate, by taking the URL to your deployment and dropping the path. For example, if your deployment is at https://source-academy.github.io:1234/some/path, then add `https://source-academy.github.io:1234` as an origin. (If you are not using a non-standard port, then you can leave the port off.)

   `REACT_APP_GOOGLE_CLIENT_ID` is the generated OAuth client ID.
1. Next, generate an API key for the Google Picker API. Go to APIs &amp; Services → Credentials. Click **Create credentials**, and select **API key**.

   A dialog will appear with the API key. Click on **Restrict key**.

   Under **Application restrictions**, select **HTTP referrers**. Then under **Website restrictions**, add your deployment URL followed by a `*`. For example, if your deployment is at https://source-academy.github.io:1234/some/path, then add `https://source-academy.github.io:1234/some/path/*`.

   Under **API restrictions**, you can either leave it at **Don't restrict key**, or **Restrict key**, and then allow the Google Drive and Picker APIs.

   `REACT_APP_GOOGLE_API_KEY` is the API key generated.




