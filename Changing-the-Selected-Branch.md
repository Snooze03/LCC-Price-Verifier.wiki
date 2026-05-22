The configuration text file is written inside the application's isolated storage sandbox, it cannot be modified or accessed directly through standard device file browsers without root privileges. 

If you need to change the branch or point the device to a different store environment, you must clear the application's persistent cache and data. This process wipes the internal configuration file and safely resets the application back to its initial bootstrapping state.

### Execution Steps:
1. On the Android device, minimize the application and open the system **Settings**.
2. Navigate to **Apps & Notifications** $\rightarrow$ **See All Apps** and select **Price Verifier**.
3. Tap on **Storage & Cache**.
4. Select **Clear Storage** (or **Clear Data**). 
5. Relaunch the application. It will prompt you with the initial setup screen to pull fresh store endpoints from the `central_server`.
