This guide was built to list the various errors and issues a developer can encounter while working on the Intulse Meetings project.  While working on the project, if you encounter issues related to development (inability to run the project, cannot access APis, etc.) please add them to this wiki for future developers to reference.

### Test Server IP Address Changes
When testing Intulse Meetings we use a virtual server.  This doesn’t happen often, but sometimes the virtual server’s IP address can change.  When it does, you need to uninstall and reinstall Jitsi Meet to the server and change the IP address that the meetings project uses for testing.  Follow the following instructions to do this:
1. Go to the hosts file on the server and your local machine (located at etc/hosts) and change the ip address that points to the website
2. Go to https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-quickstart#uninstall
3. Follow to uninstall steps (NOTE: It does not matter which folder you are in on the server when doing this)
4. Follow the install steps
    1. When prompted, use the new ip address as the host name
        1.	This will then ask you about the SSL certificate.  When it does: Generate a new self-signed certificate
5. Navigate to your jitsi-meet folder (the one with Intulse’s code)
6. Run ./deploy-local.sh (sudo bash ./deploy-local.sh)

