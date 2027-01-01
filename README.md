# lucos_root

A homescreen for lucos modules.

## Dependencies
* docker
* docker compose

## Runtime dependencies
Apache 2.4

## Environment Variables
* `LOGANNE_ENDPOINT` - where Loganne events are posted; the app won't start without it
* `KEY_LUCOS_LOGANNE` - the key sent to Loganne with each event; the app won't start without it

## Running
`nice -19 docker compose up -d --no-build`


## Building
The build is configured to run in Dockerhub when a commit is pushed to the main branch in github.