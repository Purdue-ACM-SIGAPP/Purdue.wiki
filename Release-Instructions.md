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

## Build the APK
1. `cd` into the `Purdue` directory that was created by the git clone command.
2. Run `./gradlew assembleRelease`. When that command has finished executing, an unsigned APK file that will be used for the rest of the steps can be found in `app/build/outputs/apk/app-release-unsigned.apk`

## Sign the APK
**The next two steps are extremely important!! Failure to properly sign the released application can allow other developers to impersonate you and potentially release a version of this app that wasn't approved by you to the play store. Also, if you lose the generated private key, it will be impossible for users to update the app without completely uninstalling whatever version of the app they have have installed.**

**IT IS IMPERATIVE THAT YOU KEEP THE GENERATED PRIVATE KEY SECURE AND BACKED UP**

1. Generate a private key using [keytool](http://docs.oracle.com/javase/6/docs/technotes/tools/solaris/keytool.html). For example:

        $ keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000`
This example prompts you for passwords for the keystore and key, and to provide the Distinguished Name fields for your key. It then generates the keystore as a file called my-release-key.keystore. The keystore contains a single key, valid for 10000 days. The alias is a name that you will use later when signing your app.

2. Sign your app with your private key using [jarsigner](http://docs.oracle.com/javase/6/docs/technotes/tools/windows/jarsigner.html):

        $ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore my_application.apk alias_name
This example prompts you for passwords for the keystore and key. It then modifies the APK in-place to sign it. Note that you can sign an APK multiple times with different keys.

3. **(optional)** Align the final APK package using `zipalign`.

        $ zipalign -v 4 your_project_name-unaligned.apk your_project_name.apk
`zipalign` ensures that all uncompressed data starts with a particular byte alignment relative to the start of the file, which reduces the amount of RAM consumed by an app.

## Upload the signed APK
1. Once you have built and signed the APK file, you are ready to upload it to the [google play developer console](https://play.google.com/apps/publish/)!
2. Choose the app that you would like to release from the list of applications on the google play developer console.
3. Click the APK tab on the left side of the page.
4. Choose the stage that you would like to release the app to (Production, Beta Testing, or Alpha Testing)
5. Click the blue **Upload your first APK to <stage>** button and choose the APK that you built and **signed**.
6. Follow the rest of the instructions in the google play developer console.