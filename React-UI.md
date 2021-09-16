The React UI is currently served at https://nexus.codespells.org. It's the main driver of the user experience, both in browser and in the Unreal CodeSpells game. If you want to add new Levels to the CodeSpells: The Nexus this is where you would do it. For data to persist, the frontend is backed by a [Node.js backend](https://github.com/srfoster/nexus/wiki/React-UI-Node-js-Backend), both of which have been Dockerized together (see below.)

## Installation

```
git clone git@github.com:srfoster/nexus.git
cd nexus
docker-compose -f stack.yml build
```

This `docker-compose` command runs the frontend, [backend](https://github.com/srfoster/nexus/wiki/React-UI-Node-js-Backend), and the [Racket Bridge](https://github.com/srfoster/nexus/wiki/Racket-Bridge) Docker containers. 

## Development:

```
docker-compose -f stack.yml up
```

Now you should be able to edit files in `nexus/frontend/`.  Reloading should be automatic. See localhost:3000.

## Running tests:
Note: unclear whether tests currently work. Needs testing. :) (9/16/2021)
```
docker exec -it backend npm run test
docker exec -it frontend npm run test
```

Or you can run a specific test with this command:
```
docker exec -it frontend npm test -- FileTo.test.js
docker exec -it backend npm test -- FileTo.test.js
```

## Production

1. Run `npm run build` inside the `nexus/frontend` directory.
2. Upload all files & folders generated inside `nexus/frontend/build` to the `nexus-codespells-org` bucket on AWS S3.