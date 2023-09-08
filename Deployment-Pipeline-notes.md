# Create Project on a Dokku Host
SSH into your Linode and create the application:

`dokku apps:create app-example-name`

Make sure VHOST is enabled.

`dokku domains:enable app-example-name`

## Github Actions
Use the Github actions on this project as a template

In `Settings > Secretes and Variables > Actions` create a `New Repository Secret`

`DOKKU_GIT_REMOTE_URL` should be set like `ssh://dokku@<my-server-url-or-ip>:22/<my-app-name>`.

`DOKKU_SSH_PRIVATE_KEY` is the ssh key for github to push to my server. Open the private `dokku` key and copy everything.

This Reference helped a lot https://dokku.com/docs/deployment/continuous-integration/github-actions/


## Lets Encrypt
Set the DOKKU_LETSENCRYPT_EMAIL environment variable to the email for Let’s Encrypt:

_deprecated command_
`dokku config:set app-name-example DOKKU_LETSENCRYPT_EMAIL=me@emailprovider.com`

`dokku letsencrypt:set app-name-example email <e-mail-address-here>`


Add the application and domain (I get this step for free unless I want to change the domain name):

`dokku domains:add app-name-example new-domain.my-web-url.net`

Create the SSL certificate. NGINX will automatically start serving the application over HTTPS on port 443:

`dokku letsencrypt:enable app-name-example`

Run this as a cron job so the certificate will renew automatically:.

`dokku letsencrypt:cron-job --add`

## Subdomains
Subdomains with `-` characters don't seem to work. It's fine in app names but will fail if used as a subdomain. By default the app name is set as the subdomain. If you change the subdomain rerun the Lets Encrypt steps

## A/AAAA Record
Setting a Wild card AAAA record as `*` seems to work for all apps. 

_If you have issues _
Log in to the domains web management

Add the new subdomain as an a/aaaa record.

