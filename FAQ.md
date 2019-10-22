# FAQ:: What can we help you with?
This page is an ongoing effort to capture the most frequently asked questions regarding installing and operating the MeliCERTes CSP framework.


## Authentication
**Why is my authentication module missing in OpenAM/Realms/Authentication/Modules?**

| Solution |
|:-------------|
| 1. Enter the Docker container: `docker exe -ti csp-oam /bin/bash` |
| 2. Change directory to the /opt/ssoadm `cd /opt/ssoadm` |
| 3. Run the post installation script: `./post-config-openam.sh` |
| 4. After a few minutes you should see: `! Post configuration complete!` | 
| 5. Exit the container: `exit` |
| 6. Restart csp-oam and csp-apache: `docker restart csp-oam` `docker restart csp-apache` |
| 7. The CSP-Certs should now be listed on the OpenAM Administration Page in your browser | 

