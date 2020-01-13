To enable automated Burpsuite scans via Sn1per, you must have Burpsuite Professional 2.x running with the following configuration under User options > Misc > REST API.

* REST API service enabled on port 1338/tcp (localhost)
* Allow access without API key enabled

After setting up Burpsuite, you can then run any Sn1per "web" enabled scans (ie. web/webporthttp/webporthttps) to initiate an automated Burpsuite scan against a defined target.

**Demo Video:** https://www.youtube.com/embed/fmcUvk0TyZk