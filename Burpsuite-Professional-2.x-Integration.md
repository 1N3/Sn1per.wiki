To enable automated Burpsuite scans via Sn1per, you must have Burpsuite Professional 2.x running on the same host as Sn1per with the following "User Options" set.

* REST API service enabled on port 1337/tcp (localhost)
* Allow access without API key enabled

After setting up Burpsuite, you can then run any Sn1per "web" enabled scans (ie. web/webporthttp/webporthttps) to initiate an automated Burpsuite scan against a defined target.

**Demo Video:** https://www.youtube.com/embed/fmcUvk0TyZk