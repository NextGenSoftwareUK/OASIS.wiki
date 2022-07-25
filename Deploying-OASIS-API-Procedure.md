When you need to deploy the OASIS API please make sure you follow these steps:

1. Update the version in [Startup.cs](https://github.com/NextGenSoftwareUK/Our-World-OASIS-API-HoloNET-HoloUnity-And-.NET-HDK/blob/master/NextGenSoftware.OASIS.API.ONODE.WebAPI/Startup.cs) file.
2. Update [OASIS API RELEASE HISTORY](https://github.com/NextGenSoftwareUK/Our-World-OASIS-API-HoloNET-HoloUnity-And-.NET-HDK/blob/master/NextGenSoftware.OASIS.API.ONODE.WebAPI/OASIS%20API%20RELEASE%20HISTORY.txt) file.
3. Update version in OASISDNA.json in [3 places](https://github.com/NextGenSoftwareUK/Our-World-OASIS-API-HoloNET-HoloUnity-And-.NET-HDK/wiki/Updating-OASISDNA.json).
4. Build in Release Mode.
5. Publish to [Staging](https://staging.api.oasisplatform.world). Check it works.
6. If works in staging, publish to [LIVE](https://api.oasisplatform.world).
7. Verify [LIVE](https://api.oasisplatform.world) is working.
8. Update [Postman file](https://github.com/NextGenSoftwareUK/Our-World-OASIS-API-HoloNET-HoloUnity-And-.NET-HDK/blob/master/NextGenSoftware.OASIS.API.ONODE.WebUI.HTML/wwwroot/postman/OASIS_API.postman_collection.json) and push file to [Staging ](https://staging.oasisplatform.world)and [LIVE](https://oasisplatform.world) HTML sites. 🙂

View this video for updating the Postman File: https://www.youtube.com/watch?v=kxQER1PJbrE&t=12s

View this video for step by step instructions for deploying the OASIS API:
https://www.youtube.com/watch?v=P9S8dCFi9mE&t=2s