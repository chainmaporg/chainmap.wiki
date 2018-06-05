# Github loc
https://github.com/chainmaporg/chainmap

# ChainMap web design is a web application based on Node.js

* app.js
* bin/www (the entry point)
* views
* node_modules (Node.js modules
* public (web related images styles etc.)
* deploy-chainmap.sh (remote deployment scripts)
* startNode.sh (startup scripts)
* package.json (dependency files)
* routes (javascript for service logic)
* views (ejs files which support the HTML view and integrate with the data generated within .js files - routes files)


# So for do a web development for a new page

* Change views by add the page (.ejs) and have the logic defined in the .js
* Define the GET/POST routing logic in the route/index.js or relevant
* After finishing coding, deploy to the testing server (or locally) for testing - see deploy-chainmap.sh
* To get testing done, needs to change the DB (MySQL) if necessary in testing server or locally
* startNode.sh for starting the server and start to test


