## Before we start

Let's verify that you have `docker` and `docker-compose` installed.
```bash
docker -v
# Docker version <version number>, build <commit hash>

docker-compose -v
# docker-compose version <version number>, build <commit hash>
```

## Setup
Clone the repo and make `mathbook` your active directory
```bash
git clone https://github.com/JetJet13/mathbook.git

cd ./mathbook
```
The next thing we want to do is create a config file for your local environment that is tailored to your setup. We are going to name this file `local.json`.
```
touch ./config/local.json
```
Open `local.json` in your favorite IDE and paste in the following,
```
{
  "bin": {
    "protocol": "http",
    "host": "127.0.0.1",
    "port": 4000,
    "domain": "localhost",
    "proxyPort": 4001
  },

  "github": {
    "clientId": "<CLIENT_ID>",
    "clientSecret": "<CLIENT_SECRET>"
  },
  "redis": {
    "host": "127.0.0.1",
    "port": 6379
  }
}
```
If you want your local setup to have authentication functionality, then you will need to provide a `clientId`, and a `clientSecret`. The values for those 2 properties will come from the OAuth Application that you will need to create on GitHub.

**Important Note** The docker image that we will be building using `docker-compose` will use all the values you set in your `local.json` except for `host` and `port` because those values will be overridden when we startup our docker services.

## Getting it Running
Now, all that you to do get Mathbook up and running is the following,
```bash
docker-compose build

# once building completes
docker-compose up

# or if want to keep using your terminal
docker-compose up -d
```

We can verify that everything worked by visiting `http://localhost:4001` in our favorite browser.