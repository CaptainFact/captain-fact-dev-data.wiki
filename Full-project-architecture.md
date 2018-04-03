# Backend

## [Main API](https://gitlab.com/CaptainFact/captain-fact-api)

Contains all intelligence (vote, comment, create an account...). Only used by the [Frontend](https://github.com/CaptainFact/captain-fact-frontend). It offers REST endpoints for usual stuff and websockets for all real-time interactions.

This API is **currently private** and only team can access it.

## [GraphQL API](https://gitlab.com/CaptainFact/captain-fact-api/tree/master/apps/captain_fact_graphql)

**Public** API. Gives access to most data **except personal information** such as the email addresses. It is used by the [javascript injector](https://github.com/CaptainFact/captain-fact-overlay-injector) and thus the [web extension](https://github.com/CaptainFact/captain-fact-extension).

Though not open sourced yet, the [docker image](https://hub.docker.com/r/captainfact/graphql-api/) is publicly available.

## [ATOM/RSS feed](https://gitlab.com/CaptainFact/captain-fact-api/tree/master/apps/captain_fact_atom_feed)

**Public** ATOM feed to track new comments through a classic feed reader. Not open-sourced yet, but the [docker image](https://hub.docker.com/r/captainfact/atom-feed/) is publicly available.

Production's comment feed is available here : https://feed.captainfact.io/comments