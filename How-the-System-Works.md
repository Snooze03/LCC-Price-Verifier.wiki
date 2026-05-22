This page shows how all of the layers come together to make the price verifier work

## Local Client and Server
![how-it-works-diagram](https://raw.githubusercontent.com/Snooze03/LCC-Price-Verifier/master/.github/wiki-images/how-it-works.png)

## 📡 Local Store Network Requirements
For the system to function correctly inside a physical store environment, **the `local_client` (the mobile POS scanning application) and the `local_server` instance must be connected to the exact same local area network (LAN).** 

Because local branch subnets use isolated IP spaces, network packets cannot route successfully if device interfaces operate across disparate network segments.
1. In the intial setup the local client (the price ver application) fetches the stores from the central server and once a store is selecteed, the corresponding endpoint of the store local server gets saved.
For example, in the central server we have store a, store a has 10.9.32.1:3002 configured as its endpoint, when the local client selects store a the endpoint is saved in a txt file, and the local client will use that to connect to the local server in the store