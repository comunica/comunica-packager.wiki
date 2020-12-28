The file `static/app-config.json` is a configuration file for the application. It contains information about which packages to start from and what the output package should contain.

* `packageUrls`: Using github as a base URL, this list contains paths of repositories to retrieve actors and mediators.
* `actors`: Some actors are defined in an isolated repository instead of the packages folder of Comunica, these are stored here.
* `presets`: Existing configurations to start from when choosing to import. Keys are used to display the configuration and the values are the URLs.
* `package`: What will be inside of the `package.json` of the package. Variables which will be replaced are surrounded by percent symbols (like `%package_name%`). 
* `bin`: The contents of the CLI tools

The last entries are contents of necessary files (`.gitignore`, `.npmignore`, `tsconfig.json`, `index-browser.ts`, `index.ts`).

The application makes use of caching by utilizing the `localStorage`. When updating this configuration you have to update the version number under `static/version.txt` to update each user's `localStorage`