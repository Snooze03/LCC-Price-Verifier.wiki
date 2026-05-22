This page shows how all of the layers come together to make the price verifier work

# Central Server & Client
> 📑 **Note:** The central client acts strictly as a user interface (UI) frontend for the central server. As its primary purpose is to expose server controls, its structural flow does not require separate documentation.

1. The central server is where we create/update stores along with their corresponding database configurations.
2. This approach was used to eliminate the manual configuration of each `local_server` in local store environments, the admin only needs to log in.

# Local Client & Server
This section explains how the local client and the local server interact.
## Local Server
1. When starting the local server, it initially requires authentication so it can fetch the configuration.
2. Once the local server logs into the central server, the central server returns the corresponding configuration of the store account used during login.
3. The local server saves this data into a `config.json` file and starts the server.
4. Subsequent starts or restarts will no longer require a login, as the server can read the necessary config directly from the existing configuration file.

## Local Client
![how-it-works-diagram](https://raw.githubusercontent.com/Snooze03/LCC-Price-Verifier/master/.github/wiki-images/how-it-works.png)

To decouple individual store routing information from hardcoded application logic, the `local_client` dynamically hooks into target network spaces using a centralized lookup model:
1. **Central Query:** On initial setup, the `local_client` fetches the list of all stores from the `central_server`
2. **Branch Selection:** When an administrator selects a specific branch location inside the application interface, the `local_client` gets the corresponding branch's configured local `endpoint` from the payload.
3. The application saves this endpoint string directly into a text configuration file (`.txt`) on the device filesystem.
4. Moving forward, all subsequent scan requests completely bypass the `central_server`. The app reads the address from its local configuration file and establishes a direct connection to the target `local_server` running on-premise at the store.

### 📡 Local Store Network Requirements 
For the system to function correctly inside a physical store environment, **the `local_client` and the `local_server` instance must be connected to the exact same local area network (LAN).** 
  - Because local branch subnets use isolated IP spaces, network packets cannot route successfully if device interfaces operate across disparate network segments.