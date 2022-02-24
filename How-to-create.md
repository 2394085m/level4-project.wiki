### Creation of player model

* Upload selfie to readyplayer.me

* Download [Hubs blender extender](https://github.com/MozillaReality/hubs-blender-exporter) and enable in blender extensions

* Select the head from the avatar root and scroll down to the Hubs section

* Select Morph audio feedback and type in the shape key you want to apply to it

* Export model as glt making sure to include hubs extension on the export settings

### Setting up server locally

* copy the hubs repo
* install node.js and npm
* go in the root of the hubs directory
* npm ci to install dependencies 
* npm run dev to launch local version
* visit https://hubs.local:8080/ once npm run dev has compiled successfully (may need to edit .env/hosts to include hubs.local)
* if and error occurs in loading the scene then go to console find the link requiring the SSL certificate, open in another tab, then click accept and proceed.


