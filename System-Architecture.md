This monorepo contains two local clients and two local servers. Together, these four independent systems interlock to have a production ready price verifier.

### Contents
1. 
2. 
3. 

## System Overview
![PriceVer System Design](https://raw.githubusercontent.com/Snooze03/LCC-Price-Verifier/master/.github/wiki-images/PriceVer%20System%20Design.png)

### Central Server
1. **Branch Management:** This server contains store/branch accounts containing their corresponding `Local Server` configuration such as db user, password, etc.

### Central Client
1. The **web interface** for the `Central Server.` It allows admins/developers to manage branch accounts.

### Local Server
1. **Pricing Server:** Serves as the localized endpoint for `local clients`
2. **Dynamic Configuration:** On startup, individual `Local Servers` sign in using their branch credentials to validate their session and fetch their respective configuration payloads securely.

## Local Client
1. The **Android app** installed on the store terminal. It triggers when a barcode is scanned and sends an HTTP request to the `Local Server` to fetch the item's price and details.
