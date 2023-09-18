NAME: Neema Wangare
REG NO.: SCII/00636/2020

**Current load page overview**

INTRODUCTION The current load area allows the administrator to view the devices that are connected to the system at any given time. Its other features include:

Device name
Device owner
Charge percentage as of that time
Remaining charge time till full
PROGRAM FLOW On clicking the preview of the current load area in the admin page home screen, the full list of devices with all the earlier stated features is clearly visible to the administrator(that is device name, owner, charge percentage, and remaining charge time)

**Sequence Diagram:**
     +-----------------+             +----------------+
     |     ADMIN       |             |     SYSTEM     |
     +-----------------+             +----------------+
             |                              |
             |                              |
             |                              |
             |      access admin page       |
             |         home screen          |
             |----------------------------->|
             |                              |
             |                              |
             |                              |
             |    display home screen       |
             |<-----------------------------|
             |                              |
             |                              |
             |                              |
             |  Click on current load area  |
             |             preview          |
             |----------------------------->|
             |                              |
             |                              |
             |                              |
             |       Display list of        |
             |       connected devices      |
             |<-----------------------------|
             |                              |
             |                              |