#(Re)generate web service docs

This will generate html pages documenting the API endpoints. 

Run `./node_modules/.bin/apidoc -i ./server/ -o ./docs/api/` from the project root to generate docs located in the docs/api folder. Open docs/api/index.html in your browser to view the generated documents.

#(Re)generate internal docs

With dev-dependencies installed, run `./node_modules/.bin/jsdoc server -r -d docs/server/ --readme ./README.md` from the project root to generate docs located in the docs/server folder. Open /docs/server/index.html in your browser to view the generated documents.


