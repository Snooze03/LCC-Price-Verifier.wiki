
## Step-by-step guide 
1.1. In your code editor open a terminal and in the root directory of `local_client` run the following command
```bash
bun x expo-doctor
# checks if there are any dependencies conflicts, errors etc before building the apk

bun x expo prebuild
# prebuilds the application
```
1.2. If everything went well proceed to the following steps, if not do read the outputs of each command they contain guides/reference on how too resolve the errors

2. Open the project in android studio
3.1. Open a terminal and cd into the prebuilt directory (e.g., `local_client/android/`)
3.2. run the following command to build the apk
```bash
.\gradlew assembleRelease
```
> **Note:** The initial build will take some time (on average 30minutes), but the following builds will be faster (around 1-5 minutes)

