# Names
* functions namespace: gsbtb (i.e. gsbtb_...)
* theme name: gsbtb_theme

# Functionality
## Print lists
* getPersons(limit)
* getProjects(limit)

## Show details
* getPerson(id)
* getProject(id)

## Add listing (person and organisation)
0. render form
    * addPerson()
    * addProject()
0. take in submitted form
0. forward to tool library
0. show feedback (rendered page? forward to wp page?)

## Apply
* personApplyToProject()
* projectApplyToPerson()

# Todos
0. set up basic, empty theme
0. define data model
0. mock client data (php data structures, what the tool library is supposed to be providing)
0. wordpress pluging gsbtb
    * render lists (list type (org/project), limit)
    * render form (is there wp api for that?)
    * accept results
    * forward to tool library
0. mock api (json files)
0. tool library (php wrapper of api) (config: api location, use mock api option)