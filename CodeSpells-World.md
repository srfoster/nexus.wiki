# Development

A CodeSpells World is a combo of Unreal, React, and Racket. 

The Dev Story is as follows:
A developer creates an Unreal project with an embedded browser (to display the React UI) and the ability to make TCP connections (to connect to Racket). For an example project with the plugins that facilitate these connections, see [Orb World](https://github.com/srfoster/OrbWorldVoxels). The developer can develop in Unreal against a dev version of the [React UI](./React-UI) and the [Racket Bridge](./Racket-Bridge) by running `docker-compose` on the `stack.yml` file in [this repo](https://github.com/srfoster/nexus). The embedded browser in Unreal should be pointed at localhost:3000. 

In general, development involves creating Unreal levels/blueprints. Also, the Racket Bridge can be used to create languages to interact with Unreal via Unreal.js (see [Unreal Racket package](https://github.com/srfoster/unreal)). The React UI then uses these languages to either interact with Unreal directly, or to provide coding interfaces for the user to interact with Unreal.

# Production

1. Remember to switch the embedded browser to a non-localhost URL (e.g. https://nexus.codespells.org). 
2. Package the project in Unreal (e.g. File -> Package for Windows). This produces a folder called `WindowsNoEditor`, which should now be renamed to `X.Y-world` (where X&Y are the major and minor versions of this release.) 
3. Move `X.Y-world` into your local clone of this repository: `nexus/nexus-client/World`. Rename the exe file in `X.Y-world` to `main.exe`. 
4. Open up `main.rkt` and make sure the Version number matches your new release. 
5. Delete the webcache folder inside the world folder (`X.Y-world/PROJ_NAME/Saved/webcache`). 
6. Run `raco exe --gui main.rkt` and `raco distribute X.Y main.exe`. 
7. [7Zip](https://www.7-zip.org/) the resulting `X.Y` folder. 
8. Upload `X.Y.7z` to AWS S3 at `s3://codespells-org/Nexus/Versions/`. 

To make a new version of the build live, you need to update the latest-version file on S3. This is located at: `s3://codespells-org/Nexus/Versions/latest-version`. This will force all CodeSpells installations to fetch this latest version on the next run.  