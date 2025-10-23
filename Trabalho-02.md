

---




# Delivery




### **Due date for this assignment: 23/11/2025-23h59**




### **Delivery method**




The delivery method is done through Github Classroom, using the invitation links below. Following the corresponding link, login with your github user and select your student id to make the correspondence between them and create a new group or join an existing one. If you create a new repository, the repository name should be: `<LEIC|LEIRT>2526i-<COURSE><CLASS>-<GROUP_NUMBER>`. For example:


- Group 2 for class LEIC31D from IPW course, should name the repository: `LEIC2526i-IPW31D-G02`
- Group 1 for class LEIRT51D from PI course `LEIRT2526i-PI51D-G01`.




The registration in the assignment should be done through the following Github Classroom (TBD)




The assignment should be delivered in this repository, by creating a tag called `FOCCACIA-P1`. If you need to make some changes to the delivery, just create another tag named `FOCCACIA-P1.1`, `FOCCACIA-P1.1`, etc.




# Introduction




The practical component evaluation for this course will be carried out based on the FOCCACIA (FOotball Complete Clubs Api and Chelas Internet Application), to be developed throughout the semester. This application provides access, through a web interface (hypermedia), using the information provided by the [API Football](https://www.football-data.org/).
To access this API, each student must have the API key that identifies the student application's requests (obtain by email after sign in). That key must be included in the header X-Auth-Token of each HTTP request. Note that this is a free API, and therefore it has [rate limits](https://www.football-data.org/pricing) for your requests. Be sure you understand and comply with these limits.








The development will be carried out incrementally, necessarily involving several code refactoring cycles and, therefore, it is essential that you make use of good programming practices in general, in order to reduce the effort associated with each cycle.




The development of the FOCCACIA application has 3 development cycles, phased in three parts (Part 1, Part 2 and Part 3). For each one, the deadline for delivering the solution will be defined, and it will be a non-negotiable requirement.




For each FOCCACIA functionality, the corresponding HTTP *endpoint- must be defined. The description of the application API (i.e. all application endpoints) must appear on the repository in an [OpenAPI](https://github.com/OAI/OpenAPI-Specification) file, named `docs/foccacia-api-spec.json` (or .yaml). The repository must also contain REST client compatible files (with .http extension), with the requests that validate the API, in a file named `docs/foccacia-api-test.http`.




Summary of the artifacts to be submitted upon delivery:




- OpenAPI/Swagger file with API documentation - `docs/foccacia-api-spec.[yaml|json]`
- Http files compatible with [REST Client Visual Studio Code Plugin](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) - `docs/foccacia-api-requests.http`
- Node.js FOCCACIA application files




# Functional Requirements




Develop a web application that provides a web API that follows current principals of current Web the REST principles, with responses in JSON format and that supports the following features:




- Get the available competitions. For each competition it must return the code and name.


- Get teams for a specific competition and season. For each team, it must contain the team name, country and the name and position for all its players.


- Favorite "Best XI" Groups - Each group represents a user’s selection of their favorite players from a specific competition and year.


 - Create group providing its name, description, competition and year
 - Edit group by changing its name and description
 - List all groups
 - Delete a group
 - Get group details, returns:
   - Group `name`
   - Group `description`
   - `competition` and `year`
   - List of selected players including:
     	- `playerId`
   	- `playerName`
  	- `teamId`
   	- `teamName`
	- `position`
	- `nationality`
	- `age`






 - Add a player to a group’s Best XI, for each player added, store:
   - `playerId`
   - `playerName`
   - `teamCode`
   - `teamName`


Each group may have 11 players at maximum, and each player must belong to the year and competition of the group.  


 - Remove a player from a group


- Create new user, given its username
For all group operations, a user token must be sent in the [Authorization header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) using a Bearer Token. This token is generated at user creation, and consists of a UUID string, obtained from the `crypto.randomUUID()` method.




# Non-Functional Requirements




The application must be developed with Node.js technology. To handle/receive HTTP requests, the [express](https://expressjs.com/) module must be used. To make HTTP requests, the [fetch](https://nodejs.org/dist/latest-v18.x/docs/api/globals.html#fetch) global function used.




The [API Football](https://www.football-data.org/) must be used to obtain data (query) about the teams. Here follow some resources that may be used in the implementation. These are just suggestions. Each group may use other resources available in the API. 


- Get all competitions: `http://api.football-data.org/v4/competitions`)


- Get the details of a competition for a specific season: `http://api.football-data.org/v4/competitions/<CompetitionCode>/teams?season=<year>`)


- Get the details of a team for a specific season: `http://api.football-data.org/v4/competitions/teams/<teamId>?season=<year>`)




The data that is specific to the application, which can be created, altered and deleted, namely the entire group management, in this phase must be stored in memory.


Any of the base modules of Node.js can be used. In addition to these, in this 1st part of the work, only the following modules can be used:




- express - Handling HTTP requests
- debug – Debug messages
- mocha and optionally chai - Unit tests




Any other module you intend to use must be previously discussed and authorized by the corresponding teacher.




All PUT and POST requests must send their data (except unique resource identifiers) in the request body (_body_) and not in the _query string_. The body should be handled by [builtin Express JSON middleware](https://expressjs.com/en/4x/api.html#express.json).




The server application must consist of <u>at least</u> 5 Node modules:




- <code>foccacia-server.mjs</code> - file that constitutes the entry point to the server application
- <code>foccacia-web-api.mjs</code> - implementation of the HTTP routes that make up the REST API of the web application
- <code>foccacia-services.mjs</code> - implementation of the logic of each of the application's functionalities
- <code>fapi-teams-data.mjs</code> - access to the Football API.
- <code>foccacia-data-mem.mjs</code> - access to foccacia data (groups and users), in this version stored in memory .




The dependencies between these modules are as follows:




<pre>
foccacia-server.mjs -> foccacia-web-api.mjs -> foccacia-services.mjs -> fapi-teams-data.mjs
-> foccacia-data-mem.mjs
</pre>




The server application development methodology must be as follows and in this order:




1. Design and document API routes (HTTP request type + URL+example response content) using OpenAPI/Swagger format.
2. Create HTTP requests in REST Client file (ex. FOCCACIA) to test API routes
3. Implement the server application input module: <code>foccacia-server.mjs</code>. For this module it is not necessary to create unit tests, since it must not implement any logic other than receiving some arguments from the command line (configuration), registering routes and starting the web server. This module can be built as each route in <code>foccacia-web-api.mjs</code> is implemented.
4. In the <code>foccacia-web-api.mjs</code> module, implement the API routes one by one.
- For each route implemented, use REST Client to verify the correct functioning of that route.
- Only move on to implementing the next route when the previous one is fully implemented and tested.
- For each route, create a request in the REST Client file that validates it.
- In this phase of the implementation of the module <code>foccacia-web-api.mjs</code> **use local data (*mock- of <code>foccacia-services.mjs</code>)**, that is, testing must be performed without access to the API Football or memory storage.
5. Implement application services in `foccacia-services.mjs` module.




- Follow an approach similar to the one used in `foccacia-web-api.mjs` in the development of the features of this module and respective unit tests.
- `foccacia-services.mjs` module unit tests must be run without access to the API Football (`fapi-teams-data.mjs`). That is, create a mock for that access.




6. Implement data access modules:




- <code>`fapi-teams-data.mjs`</code> - access to the API Football.
- <code>`foccacia-data-mem.mjs`</code> - access groups data.
