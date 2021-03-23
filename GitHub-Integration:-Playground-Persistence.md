# User Interface and Flow
When the user first opens the GitHub menu, they will see the following:\
![GitHub menu before authorization](https://user-images.githubusercontent.com/47176493/111122601-38922080-85a9-11eb-9356-3672f0e3fc4b.png)

Clicking on the Log-In button will open a new window that will handle the GitHub OAuth workflow. The window is directed to the GitHub page of the app, as defined by the Client ID. If the user accepts the authorization, GitHub redirects the window to a Source Academy callback page. The callback page retrieves an access code from the browser address, and communicates with the backend to exchange it for an auth token.\

If the frontend has the auth token, the user considered logged in, and the GitHub menu will now appear as follows:\
![GitHub menu after authorization](https://user-images.githubusercontent.com/47176493/111123349-2ebced00-85aa-11eb-97af-c9c44de16667.png)

<Work in progress. This wiki page will be completed when the Save/Save As/Open functionality has been completed>

# Setting the Client ID
In order for the user to new window to be directed towards the correct GitHub OAuth page, the Client ID needs to be set in the .env file.\

To find the apps that have Client IDs, open the organization's Settings, and then click on Developer Settings.\
![Settings](https://user-images.githubusercontent.com/47176493/111125495-9e33dc00-85ac-11eb-89bc-dc81066402f2.png)
![Developer Settings](https://user-images.githubusercontent.com/47176493/111125666-d4715b80-85ac-11eb-8173-06f19715b9df.png)

There you should be able to find the OAuth apps. If you are deploying locally for testing, open the Localhost app. If you are deploying for public use, open the GitHub Pages app. The Client ID can be found on the page.\
![OAuth apps](https://user-images.githubusercontent.com/47176493/111125847-04b8fa00-85ad-11eb-95fd-e8b3f67300e2.png)

Find the REACT_APP_GITHUB_CLIENT_ID variable in the .env file. Set it to the Client ID.\
![image](https://user-images.githubusercontent.com/47176493/112078901-2f610f00-8bba-11eb-91f6-4e6a08cd9fe2.png)

Set REACT_APP_GITHUB_OAUTH_PROXY_URL variable below it to the url of the backend address where the OAuth proxy is saved. Check the backend documentation or with the team to find out where it is currently hosted.