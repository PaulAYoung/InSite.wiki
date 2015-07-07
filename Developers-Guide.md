This page has some instructions for people who want to get into the guts of InSite to change or create functionality. 

# Setup

InSite uses [node.js](http://nodejs.org/)(or [io.js](http://iojs.org/)) along with gulp, riotjs, browserify, and several other modules. To setup the project, make sure you have either node.js or io.js installed, then in the project directory, run:

    npm install

This will install all requirements locally. 

# Scripts

There are several scripts defined to take care of common tasks:
* npm build - builds the project into the www/ directory
* npm run-script watch - builds the project to www/ and sets a watch so that the project will automatically be rebuilt when changes are made. 
* npm start - serves the www/ folder to http://localhost:8080/
* npm test - runs some tests of code. Test coverage is not great currently. 

