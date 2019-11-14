# Check if CSP local node is correctly installed
This is a checklist to verify the connectivity and proper state of a new CSP local node installation. These checks are carried out between the local, central, and debug nodes. They cannot be carried out on just the local node.

First, verify that the network/server/application configuration is correct.

1. Run a docker stats to verify that all the services are up
> docker stats --all --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}" --no-stream | sort
2. Check if the integration layers can communicate with each other. Send the following curl from debug to local, from central to local, and from local to debug.

> cd /opt/csp/apache2/ssl/server
 
> curl --cacert ../ca/common-external-ca.crt   --key csp-external.key   --cert csp-external.crt  https://integration.debug.env.domain:5443/apiversion/

NB: Remember to use the correct target URL.

<ol>
  <li>Log in to central.env, add new local CSP to CSP_ALL and nuke</li>
  <ol>
    <li>After adding the local CSP to CSP_ALL, click the nuke button</li>
    <li>Verify that the local CSP received the new team (debug) and that CSP_ALL and CSP_SHARING central trust circles are synced with central.env</li>
  </ol>
  <li>Set up LTC::CSP_SHARING for this run</li>
  <ol>
    <li>Edit LTC::CSP_SHARING in the local CSP and add only the new team and debug</li>
    <li>Do the same in the debug.env CMM(TC)</li>
    <li>When the two teams exist in each others LTC::CSP_SHARING, then all automatic sharing will be exclusively between those two CSPs without spamming other CSP nodes</li>
  </ol>
  <li>Configure sharing policies to allow sharing of contacts</li>
  <ol>
    <li>In the local CSP go to integration-ui and put “share as is” in the “contact” datatype (this is needed for the CMM test cases)</li>
    <li>The datatypes “event”, “threat”, “incident” should also be “share as is”</li>
  </ol>
  <li>Check if SMTP config is working</li>
  <ol>
    <li>Check if the local CSP received any regular reports in the mailbox of the user that was specified as sender in the CSP SMTP configuration. _This is an indication that the services can send/receive emails_</li>
  </ol>
  <li>Check MISP configuration</li>
  <ol>
    <li>Make sure that the local CSP configured MSIP according to the latest installation manual version. This includes checking configuration values such as MISP.org</li>
    <li>Verify that the integration user is present</li>
    <li>Ensure that SSO works and at least one oAM user has a corresponding MISP user</li>
  </ol>
</ol>

Having passed the above checks, the test cases can be carried out.

Tips
- Do the first negative test case in IntelMQ at the very end
  - The test case breaks IntelMQ and you want to avoid trying to fix it before you run the rest of the test cases
  - Remember to fix the broken IntelMQ configuration
- When you have to verify that an event/message arrived successfully at your end, then you can share your own screen with the other party for validation. 
- If both parties are using Windows, then you can join the conference that was created during the VCB test cases without having to exit the current video conference.
- In Chrome, if the browser has not been set up to access the MeliCERTes CA certificate, then: 
  - The other party will join the videoconference and the main screen (iframe) will show an error message that https://vc.cert.preprod... is down. The error is due to the unknown certificate warning and fails due to the iframe.
  - The other party should copy the link that is showing in the middle of the screen (the one that starts with https://vc....) and paste it on a new tab. Then they can bypass the warning and it should take them to a bare Jitsi. They can close this tab and refresh the previous one (the normal videoconference one). The iframe will work now.
***

# Reset local CSP VM to a clean state
| WARNING: This procedure will reset your local CSP and erase all data |
|:-------------|
| The procedure documented below will reset the CSP VM to its initial clean state. There will be a total loss of all data. Please be very careful if and when to execute these instructions.​ |

### Troubleshooting Checks
The following prerequisites are required for the procedure to be completed

**Prerequisites**

| Required infrastructure/feature | Yes/No |
|:--------------------------------|:------:|
| Internet connection​             | Yes    |
| Command line (terminal) access  | Yes    |

**Required inputs**
Requested input from supported local CSP:
1. /tmp/spring.log

### Resetting CSP
The following commands should be executed to reset:

| Execute at CSP VM prompt |
|:-------------|
| ``docker stop `docker ps -q` && docker kill `docker ps -q` && docker rm `docker ps -q -a` ``<br>``docker volume rm `docker volume ls -q` ``<br>``docker rmi `docker images -q` && docker system prune -f && docker volume prune -f && docker network prune -f ``<br>`rm -fr /opt/cspinst/.clientconf* /opt/csp/* /root/*conf /root/*env `<br>`reboot.​ `|


