We are using a modified version of the "MERN" stack:

Typically: 
- MongoDB database
- ExpressJS server
- ReactJS UI library
- NodeJS runtime 

Our stack:
- MongoDB database: Mongoose Object Data Manager for enforcing data structure, MongoDB Atlas for cloud database
- NextJS: full-stack ReactJS framework. Includes React for the frontend, as well as an Express-like backend via the API routes.
- NodeJS runtime still needed to run the app on the server


## NextJS Benefits

* Rendering style on per-page basis: Some pages can be statically generated for speed, while others that depend on dynamic data can be generated dynamically.
* Smart routing system for pages and API routes. Any file included in the `pages` directory is automatically assigned as a page route. Any files in `pages/api` are automatically assigned as an API route.
* One bundle / server, instead of a separate front-end/back-end server.