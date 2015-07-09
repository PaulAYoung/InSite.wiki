This page has some instructions for people who want to get into the guts of InSite to change or create functionality. 

# Setup

InSite uses [node.js](http://nodejs.org/)(or [io.js](http://iojs.org/)) along with gulp, riotjs, browserify, and several other modules. To setup the project, make sure you have either node.js or io.js installed, then in the project directory, run:

    npm install

This will install all requirements locally. 

# Scripts

There are several scripts defined to take care of common tasks. They should be run in the terminal from the root directory of the project. 
* `npm build` - builds the project into the www/ directory
* `npm run watch` - builds the project to www/ and sets a watch so that the project will automatically be rebuilt when changes are made. 
* `npm start` - serves the www/ folder to http://localhost:8080/
* `npm test` - runs some tests of code. Test coverage is not great currently. 

If you're curious what these are doing behind the scenes, these scripts are defined in the package.json file. build and watch both run gulp commands that are defined in gulpfile.js.

# Changing things

Code for InSite is contained in the src folder. 

## HTML/CSS

The only html file used by insite is the index.html file. 
The css folder contains css configuration for InSite. 

Additionally, some other libraries, such as [bootstrap](getbootstrap.com/) are included by default. 


## javascript

Custom javascript code is contained in src/javascript. The build process uses app.js as an entry point for a [Browserify](http://browserify.org/) build, which will include all other javascript imported using the require function. 

## UI Elements

Also in the javascript folder are several ".tag" files. These are [Riot](https://muut.com/riotjs/) tags that form the UI of InSite. Look at the Riot documentation for details on the tag syntax. 

To add a tag, you must do three things:
* create ".tag" file
* require the tag file in app.js
* add the tag where appropriate in index.html

When edition or creating tags, note that [Bootstrap](http://getbootstrap.com/) is used in the project. 