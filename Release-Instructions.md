# Releasing the initial version
## Create a Google Play developer account
1. Visit the [Google Play Developer Console](https://play.google.com/apps/publish/).
2. Enter basic information about your **developer identity** - name, email address, and so on. You can modify this information later
3. Read and accept the **Developer Distribution Agreement** for the United States.
4. Pay a **$25 USD registration fee** using Google Wallet. If you don't have a Google Wallet account, you can quickly set one up during the process.
5. When your registration is verified, you'll be notified at the email address you entered during registration.

## Create the App in the Google Play developer console
1. Click the blue **Add new application** button at the top of the developer console.
2. Choose the **default language** and give the app a **title** (this is the name that will appear in the play store for the app).
3. Click **prepare store listing**.
4. On the **Store Listing** page, fill out the form with any details that you would like to include in the play store listing. This includes **screenshots**, **graphic assets**, a **feature graphic**, and an optional **promo video**.

## Getting the code
**The rest of this guide assumes that you are using a Mac/Linux. If you are using Windows, please contact** @Purdue-ACM-SIGAPP/purdue-application-team 

1. Open a terminal. If you are on a mac, this can be done by searching with spotlight for the **Terminal** app.
2. Use the `cd` command to change to a directory where you would like to store the code for the app. Note: The next step will create a folder called `Purdue` in whatever directory you have used `cd` to enter.
3. Clone the github repository by running `git clone https://github.com/Purdue-ACM-SIGAPP/Purdue.git`
4. If you were given a **tag**, **branch**, or **commit** ID to check out for this version, then run `git checkout <tag/commit>` (replace <tag/commit> with the tag, branch, or commit ID)

## Set up the Android SDK
1. Download **Android Studio** by clicking the blue button on the right side of https://developer.android.com/sdk/installing/studio.html
2. Install **Android Studio** by dragging the Android Studio app to your Applications folder.
3. Launch **Android Studio** from your Applications folder.

## Build the APK
## Sign the APK
## Upload the signed APK