# Backend

Backend is not open-sourced yet, but docker images for the GraphQL API and the ATOM feed are made available.

## Main API

* Private (team only)
* Contains all intelligence (vote, comment, create an account...)
* Only used by the [Frontend](https://github.com/CaptainFact/captain-fact-frontend)
* Offers **REST endpoints** for usual stuff and **websockets** for all real-time interactions
* **Only team** can access the docker image at the moment

_Source code: https://gitlab.com/CaptainFact/captain-fact-api <br>_
_Docker image: https://registry.gitlab.com/captainfact/captain-fact-api <br>_
_Servers: [Production](https://api.captainfact.io) | [Staging](https://api.staging.captainfact.io)_


## GraphQL API

* **Public** API
* Gives access to most data **except personal information** such as the email addresses
* It is used by the [javascript injector](https://github.com/CaptainFact/captain-fact-overlay-injector) and thus the [web extension](https://github.com/CaptainFact/captain-fact-extension).

_Source code: https://gitlab.com/CaptainFact/captain-fact-api/tree/master/apps/captain_fact_graphql <br>_
_Docker image: https://hub.docker.com/r/captainfact/graphql-api <br>_
_Servers: [Production](https://graphql.captainfact.io) | [Staging](https://graphql.staging.captainfact.io)_

## ATOM/RSS feed

**Public** ATOM feed to track new comments through a classic feed reader.

_Source code: https://gitlab.com/CaptainFact/captain-fact-api/tree/master/apps/captain_fact_atom_feed <br>_
_Docker image: https://hub.docker.com/r/captainfact/atom-feed/ <br>_
_Servers: [Production](https://feed.captainfact.io/comments) | [Staging](https://staging.feed.captainfact.io/comments)_

# Frontend

Frontend is **completely** open sourced (mostly under AGPL3).

## Website

The one you see on https://catpainfact.io. Uses the main API.

_Source code: https://github.com/CaptainFact/captain-fact-frontend_

## Injector

Injects overlays on HTML5 videos with the community verifications. Used on Thinkerview's website to provide information without the need for a browser extension.

_Source code: https://github.com/CaptainFact/captain-fact-overlay-injector_

## Web extension

Uses the injector to automatically inject the overlay on verified Youtube videos. Works on Chrome and Firefox.

_Source code: https://github.com/CaptainFact/captain-fact-extension <br>_
_Chrome extension: https://chrome.google.com/webstore/detail/captainfact-beta/fnnhlmbnlbgomamcolcpgncflofhjckm <br>_
_Firefox addon: https://addons.mozilla.org/en-US/firefox/addon/captainfact/_

