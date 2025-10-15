The overall idea is that this will be a simple website where users can play a variety of small games. 

The site has the following technical requirements:
* Uses the latest Angular version
* Uses a microfrontend architecture, with a host app serving as the main container, and each game being a different remote 
* Uses NX for monorepo management, with each microfrontend being a different project in the monorepo
* We use native federation (not module federation) to connect the microfrontends
* Uses the latest typescript
* Builds the pieces using the angular and NX CLIs where possible
* Uses native CSS styling
* Uses ESM everywhere instead of CommonJS

For our initial version scope we want the following:
* The host app
* A nav bar on the left with links to open each remote app in the host
* 2 remotes with a placeholder screen
