Welcome to the v4w_website wiki!

## FOLDER OVERVIEW
The structure is organised as follows (or at least the main files, there are much more):
` -- app                   --> flask app`
  `|-- .py files           --> init, routes, form, error : basic flask functionalities that usually call methods on interface.py`
  `|-- static              --> assets (images, icons), CSS and js`
  `|-- templates           --> HTML files`
  `|-- src                 --> python source code`
    `|-- interface.py      --> receives all calls from routes and delegate them to the correct python library in libpy`
    `|-- libpy             --> python libraries`
      `|-- lib_comm.py     --> communication between python and javascript`
      `|-- lib_graph.py    --> networkx graph, dijkstra, search for paths`
      `|-- lib_search.py   --> fuzzywuzzy, search words, find the match in the database  `
      `|-- lib_database.py --> cope with database (sqlite)`

## GENERAL STRUCTURE
The map page uses Leaflet and Bootstrap for the graphic, and basically have a form which handles the different search types (single address, path, and settings as boat, tide, walking, etc..). 
The form is sent to the python-flask back end which interprets and deal with what has to be done, and answer back with a dictionary. 

## and the rest?
More info will follow later