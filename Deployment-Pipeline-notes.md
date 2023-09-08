# Create Project on a Dokku Host
SSH into your Linode and create the application:

`dokku apps:create app-example-name`

Make sure VHOST is enabled.

`dokku domains:enable app-example-name`

