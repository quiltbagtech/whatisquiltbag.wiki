
**grokking the lanugage of vim**

* basics of vim: hjkl
* left down up right
* bwe
* back a word, forward a word, forward to end of a word
* it's a text editor with a built in programming language
* it gives you a programming language that is specific to editing text
* dw: deletes a word
* dd: delete a line
* a lot of people will learn those commands and put them in a list
* the power comes when you think of it as a 
* d is a command that deletes until the thing you give it
* c is a command that deletes then puts it into insert mode
* you can set a mark with ma, then return to it with 'a
* "operator pending mappings"
* but if you think of them as functions instead of keyboard shortcuts, you get a balooning group of things you can do
* typing help motion in vim will give you a long list of motions
* if you have a motion, you can do any number of operator pending mappings with it
* f command then character goes to the next instance of that character  
* ; to repeat that command
* % is a motion will go between matching instances of parenthesis

* is there an overlap between commands and motion?
** yes, i motion in normal will insert, i inside a command will do something inside
* g/one/s/hello/goodbye/ will replace all instances of hello on lines with one to goodbye
* favorite tutor? vimtutuor. not perfect because it's 30 years old
* how long did it take you to get good? I have a good muscle memory, as a musician, I found the right set of plugins

**signal/textsecure/redphone**

link: is.gd/signallt

**couchdb**

* a nosql database
* not talking about the difference between sql and nosql
* Document-based NoSQL database
* All documents are JSON
* RESTful API --use curl, Ajax, etc.
** you can even serve files!
* Futon GUI management tool
* easy install
** prebuilt installers for mac and windows, unix friendly too of course
* puts a icon of a person on a couch in your menu bar
* Futon: GUI admin included
* if you click on the toolbar it goes to http://127.0.0.1:5984
* http://127.0.0.1:5984/_utils puts you in Futon
* the difference between the Futon side and the JSON side, the JSON side is just flat JSON files
* couchdb is unique in that it doesn't have any special tools to query things
* if you need a sql database you should use a sql database
* example blog database
* url/ablogdemo would just give you info about the database
* url/ablogdemo/_all_dogs gives you overview about all that data
* url/ablogdemo/all_docs?include_docs=true gives you the full JSON 
* you could use javascript and grab that url and use it like any other API
* you can write queries in temporary view in javascript
* you have to choose what order to put them in, it's not guaranteed
** doc.postdate sorts by date
* the other thing is that it's non-standardized
* you can put whatever JSON you want, you don't have to say, this is my table this is my field
* if you want to find the ones with the field comment, javascript if doc.comment
* does it have to go through every row when it runs? not sure
* how do you put data in? easy way: new document in Futon, perl way: make a curl post request
* what is the benefit of a non-relational structure? fast reads and writes; multiple master replication sets
* in nosql, there is a lot of repitition, just write it and store it
* a lot of static sites use JSON for their content, so you can use this with the JSON
** if I want to draw a relation I can, but it's not at the database level

**Algorithmic Mobiles**

* a mobile is basically just a recursive tree
* eventually got a program to output the stl files to send to the 3d printer
* Karsten Schmidt has a lot of 3D libraries
** doesn't have a library for "make things round"
* found unlekker - Marius Watz
** make spheres that look like spheres
* it kind of doesn't matter how much they weigh
* they're really light, so you have to trust the math
* there's no holes to hook on, so they don't stay in very well
* also it's not a solid object
* 3D printers trace a solid on the outside, and lattice on the outside
* it's wasteful to try printing them solid
* learned how to solve cubic equations
* thinking of it from the top down was wrong, the easier thing to grasp is starting from the bottom and building it up
* software: topescope: eyeballing a shape; meshlab: get files from sketchup, export to stl; netfab: good for checking the shape and making sure it doesn't have weird holes that will mess up the print



**RESTful APIs/ Refuge Restrooms** 

* entering restrooms that are gender neutral or otherwise safe for trans/gnc people
* safe2pee ended 2013-2014
* a developer asked if she could take over the records to seed a databse
* started refuge restrooms in ruby on rails
* 2015: had 2 months to write an iOS app, decided to use refuge restrooms
* http://www.refugerestrooms.org
* ruby on rails on heroku
* completely open source
** website 
** ios app
* because there's an api, there's an android app
* there's a webapp in development for housing
* github.com/refugerestrooms
* queer youth hackathon 2015
* API only has get requests
* the iphone app is just connecting to the web database
* is there any supervision? no, there's no monitoring; the original coder has looked through it occassionally
* License on the data? open
