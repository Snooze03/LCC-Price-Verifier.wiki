This page shows how all of the layers come together to make the price verifier work

## Local Client and Server
![how-it-works-diagram](https://raw.githubusercontent.com/Snooze03/LCC-Price-Verifier/master/.github/wiki-images/how-it-works.png)

To decouple individual store routing information from hardcoded application logic, the `local_client` dynamically hooks into target network spaces using a centralized lookup model:
1. **Central Query Phase:** On initial setup, the `local_client` fetches the list of all stores from the `central_server`
2. **Branch Selection:** When an administrator selects a specific branch location inside the application interface, the `local_client` gets the corresponding branch's configured local `endpoint` from the payload.
3. **Persistent Local Mapping:** The application saves this endpoint string directly into a text configuration file (`.txt`) on the device filesystem.
4. **Decentralized Execution Phase:** Moving forward, all subsequent scan requests completely bypass the `central_server`. The app reads the address from its local configuration file and establishes a direct connection to the target `local_server` running on-premise at the store.

### 📡 Local Store Network Requirements 
For the system to function correctly inside a physical store environment, **the `local_client` and the `local_server` instance must be connected to the exact same local area network (LAN).** 
  - Because local branch subnets use isolated IP spaces, network packets cannot route successfully if device interfaces operate across disparate network segments.

## Changing the Selected Branch (App Reset)

