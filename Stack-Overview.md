## TL;DR

- We are using NextJS and MongoDB for our stack. 
- JavaScript across the whole stack: No "mental shifts" needed when switching between front-end, back-end, and database coding.
- NextJS gives us the benefits of React on the front-end, with per-page choice on how to render. This means we can fine tune each page to make sure everything loads quickly.
- NextJS packages everything nicely: one bundle to deploy to Heroku. No need to manage separate front-end and back-end server.


## Longer Explanation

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