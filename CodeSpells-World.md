# Development
A CodeSpells World is a combo of Unreal, React, and Racket. 

The Dev Story is as follows:
A developer creates an Unreal project with an embedded browser (to display the React UI) and the ability to make TCP connections (to connect to Racket). For an example project with the plugins that facilitate these connections, see [Orb World](https://github.com/srfoster/OrbWorldVoxels). The developer can develop in Unreal against a dev version of the [React UI](./React-UI) and the [Racket Bridge](./Racket-Bridge) by running `docker-compose` on the `stack.yml` file in [this repo](https://github.com/srfoster/nexus). The embedded browser in Unreal should be pointed at localhost:3000. 

