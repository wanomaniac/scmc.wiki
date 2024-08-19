# How to get started!
SCMC isn't too complicated for most server owners, i believe even the most dumbest people could understand how to use this (Exaggerating) but SCMC usually does everything for you and even provides feedback for you 

## Explaination on config
soon

## How do i use different ports properly
Its pretty easy, you just require
* A domain
* Access to DNS settings
* Some form of intelligence with domains
* Prayers and tape.

So let's get started!

### First step 
You need to go to your dashboard for your domain provider (I use namecheap) & go to dns settings!
<img width="1241" alt="My DNS settings via namecheap" src="https://github.com/user-attachments/assets/b108abd3-5733-4d5f-8caf-0553b882676e">
What do you do there? Create an SRV Record. It should look like this
<img width="1105" alt="Preview of SRV record" src="https://github.com/user-attachments/assets/4f5863c6-9c35-4f5f-8d65-e471dd771aa6">
Follow this instructions
* Enter this in Service, "_scmc"
* Enter this in protocal, "_tcp.yoursubdomain" - Example like _tcp.thugshakerj or _tcp.example
* The priority & weight are up to you but its recommanded to put 0 & 5
* As the for the port, its obvious, enter in the port you are planning to use
* The target should be your full domain including subdomain (thugshakerj.dimbot.xyz)
* Leave the time as automatic.

And now your scmc instance is now global with its new port? No results yet, the changes may be still going through. (Propagating takes time)

And that should be all
