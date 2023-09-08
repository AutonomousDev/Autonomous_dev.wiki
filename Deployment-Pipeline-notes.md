# Create Project on a Dokku Host
SSH into your Linode and create the application:

`dokku apps:create app-example-name`

Make sure VHOST is enabled.

`dokku domains:enable app-example-name`

# Github Actions
Use the Github actions on this project as a template

In `Settings > Secretes and Variables > Actions` create a `New Repository Secret`

`DOKKU_GIT_REMOTE_URL` should be set like `ssh://dokku@<my-server-url-or-ip>:22/<my-app-name>`.

`DOKKU_SSH_PRIVATE_KEY` is the ssh key for github to push to my server. Open the private `dokku` key and copy everything.

This Reference helped a lot https://dokku.com/docs/deployment/continuous-integration/github-actions/

## Subdomains
Subdomains with `-` characters don't seem to work. It's fine in app names but will fail if used as a subdomain. By default the app name is set as the subdomain. 
