### Check if CSP local node is correctly installed
***
This is a checklist to verify the connectivity and proper state of a new CSP local node installation.

First, verify that the network/server/application configuration is correct.

1. Run a docker stats to verify that all the services are up
> docker stats --all --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}" --no-stream | sort
2. Check if the integration layers can communicate with each other. Send the following curl from debug to local, from central to local, and from local to debug.

> cd /opt/csp/apache2/ssl/server
 
> curl --cacert ../ca/common-external-ca.crt   --key csp-external.key   --cert csp-external.crt  https://integration.debug.preprod.melicertes.eu:5443/apiversion/

Note: don’t forget to use the correct target url each time