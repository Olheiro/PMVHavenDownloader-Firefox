# PMVHavenDownloader-Firefox
Firefox extension to download videos from PMVhaven.com

Download individual videos from PMVHaven.com as MP4, choose resolution, and auto-name files with title, creator and uploader.

**FEATURES:**
- Automatically identifies the video's title, creator and uploader and estimates file sizes.
- Option to download the original, non-transcoded file or specific resolutions.
- Remuxes the download video file to preserve metadata if downloading transcoded files.
- Resolutions can be selected individually or all at once.
- File names can be edited manually.
- Resolution, creator and uploader can be individually selected to appear in the name of saved files.
- Download status and progress is shown.
- Downloads can be paused or canceled individually.
- Automatically retries the download 10 times in case of failure.
- Toolbar icon shows when a download has finished or failed.
- Dark and light mode available (dark is default).
- No data is ever collected or transmitted, all processing is done locally.

**INSTALLATION:**
The extension cannot be installed directly from Mozilla anymore because they are prudes who frown upon extensions to download adult content. The only options are to load the extension temporarily (which requires loading again time you open Firefox) or to use Firefox Developer Edition to have it permanently installed. Note that version 1.205 and below cannot be installed because the extension ID is blocked by Mozilla. Version 1.206 onward use a different ID and that's the only change in relation to 1.205.

For a temporary installation on regular Firefox, follow the steps below:

- On Firefox, type about:debugging in the address bar.
- Click on _This Firefox_ on the left.
- Click on _Load Temporary Add-on..._
- Locate the .zip file with the extension.
- Click the _Extensions_ button on the toolbar or type about:extensions in the address bar and click on the extension's card to pin the icon to the toolbar or allow the extension in incognito windows as desired.

For a permanent install on Firefox Developer Edition, follow these steps:

- Type about:config in the address bar.
- Search for xpinstall.signatures.required and set it to false.
- Type about:addons in the address bar.
- Click on the cog icon and select _Install Add-on From File..._
- Locate the .zip file with the extension.
- Click the _Extensions_ button on the toolbar or type about:extensions in the address bar and click on the extension's card to pin the icon to the toolbar or allow the extension in incognito windows as desired.

**DISCLAIMERS:**
- I am not affiliated with or otherwise represent PMVHaven.com.
- This extension was coded using Claude AI.
- Neither PMVHaven or I am responsible for any damage or loss that may occur due to the use of this extension.
- This extension is licensed under the Unlicense.
