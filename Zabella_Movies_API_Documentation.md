# Zabella Movies API Documentation

**Project:** Zabella Movies API\
**Version:** 1.0.0\
**Runtime:** Node.js\
**Framework:** Express.js\
**Database:** Firebase Cloud Firestore\
**API testing:** Postman

------------------------------------------------------------------------

## 1. Project Overview

Zabella Movies API is a REST API for managing movie-related information
stored in Firebase Cloud Firestore. It provides endpoints for movies,
genres, directors, actors, movie-actor relationships, and reviews.

The API supports: - Retrieving all records and individual records. -
Creating, replacing, partially updating, and deleting records. - Admin
authentication for write operations. - Validation of data types,
required fields, rating ranges, and related record IDs. - Retrieving a
movie together with its genre, director, cast, reviews, and average
review rating.

The active entry point specified by `package.json` is `server.js`.

## 2. Technologies and Dependencies

  Technology           Purpose
  -------------------- ------------------------------
  Node.js              JavaScript runtime
  Express.js           HTTP server and routing
  Firebase Admin SDK   Server-side Firebase access
  Cloud Firestore      Database
  CORS                 Cross-origin request support
  Postman              API endpoint testing

Dependencies are listed in `package.json`: - `express` -
`firebase-admin` - `cors`

Use a Node.js version that supports the built-in `fetch` API (Node.js 18
or newer is recommended).

## 3. Project Structure

``` text
Zabella_API_Postman/
├── configuration/
│   └── firebaseConfig.js
├── controllers/
│   ├── actorController.js
│   ├── directorController.js
│   ├── genreController.js
│   ├── movieActorController.js
│   ├── movieController.js
│   └── reviewController.js
├── postman/
│   └── Zabella_Movies_API.postman_collection.json
├── routes/
│   ├── actorRoutes.js
│   ├── directorRoutes.js
│   ├── genreRoutes.js
│   ├── movieActorRoutes.js
│   ├── movieRoutes.js
│   └── reviewRoutes.js
├── utils/
│   ├── asyncHandler.js
│   └── firestoreCrud.js
├── .env.example
├── package.json
├── README_POSTMAN.md
├── server.js
└── server.legacy.js
```

**Important:** The current `package.json` starts `server.js`. That file
defines the active API routes directly using a shared CRUD helper. The
`controllers/` and `routes/` directories contain a modular
implementation, but the active `server.js` does not mount those route
modules. This documentation describes the behavior of the active
`server.js`.

## 4. Installation and Configuration

### Requirements

-   Node.js and npm
-   A Firebase project with Cloud Firestore enabled
-   A Firebase Admin service-account JSON file
-   Postman (for manual API testing)

### Installation

1.  Open a terminal in the `Zabella_API_Postman` project folder.
2.  Install the dependencies:

``` bash
npm install
```

3.  Place your Firebase Admin service-account JSON file in the project
    folder and name it `serviceAccountKey.json`.
4.  Start the API:

``` bash
npm start
```

For development with Node's watch mode:

``` bash
npm run dev
```

The server uses port `3000` by default. If the `PORT` environment
variable is set, it uses that value instead.

When the server starts successfully, the terminal displays a message
similar to:

``` text
Server running at http://localhost:3000
```

### Environment example

The project includes `.env.example` with these example settings:

``` env
PORT=3000
GOOGLE_APPLICATION_CREDENTIALS=./serviceAccountKey.json
CLIENT_ORIGIN=http://localhost:5173
```

**Configuration note:** The active `server.js` currently imports
`./serviceAccountKey.json` directly and calls `cors()` without using the
environment variables shown in `.env.example`. Therefore, the
service-account file must be present at the path expected by `server.js`
unless the active code is changed to use environment-based
configuration. The example environment file alone does not configure the
active server.

### Firebase setup

The API initializes Firebase Admin and obtains a Firestore database
instance. The service-account file gives the server privileged access to
the Firebase project.

Keep this file private. Never commit it to a public repository, include
it in public documentation, or send it to other people. If a real
service-account key has been exposed in a shared archive or repository,
revoke or rotate that key in Google Cloud/Firebase and configure a new
private key.

## 5. Base URL and Request Format

Local base URL:

``` text
http://localhost:3000
```

The server accepts both route styles because it removes the `/api`
prefix before routing:

``` text
http://localhost:3000/movies
http://localhost:3000/api/movies
```

Use JSON for request bodies that create or update records.

Recommended request headers:

``` http
Content-Type: application/json
```

For protected write requests, also include:

``` http
Authorization: Bearer YOUR_FIREBASE_ID_TOKEN
```

## 6. Authentication and Authorization

### Login

**Endpoint:** `POST /auth/login`

This endpoint authenticates a user through Firebase Authentication using
an email and password. The API only allows the configured administrator
account to complete the login.

Request body:

``` json
{
  "email": "admin@example.com",
  "password": "your-password"
}
```

Successful response (example structure):

``` json
{
  "message": "Login successful",
  "email": "admin@example.com",
  "token": "FIREBASE_ID_TOKEN",
  "expiresInSeconds": 3600
}
```

Use the returned `token` as a Bearer token in protected requests.

### Access rules

  -----------------------------------------------------------------------
  Request type                        Access
  ----------------------------------- -----------------------------------
  GET                                 Public

  OPTIONS                             Allowed

  POST                                Admin authentication required,
                                      except login

  PUT                                 Admin authentication required

  PATCH                               Admin authentication required

  DELETE                              Admin authentication required

  POST `/auth/login`                  Login endpoint; no existing Bearer
                                      token required
  -----------------------------------------------------------------------

A missing token returns HTTP `401`. An invalid token also returns HTTP
`401`. A signed-in user whose email does not match the configured
administrator account receives HTTP `403`.

The configured administrator email is defined in `server.js`. Change it
there only as part of a deliberate configuration change.

## 7. API Endpoints

All endpoints below can be prefixed with `/api` or used without it.

### 7.1 Movies

  Method   Endpoint                Description
  -------- ----------------------- ---------------------------------------------
  GET      `/movies`               Retrieve all movies
  GET      `/movies/:id`           Retrieve one movie
  GET      `/movies/:id/details`   Retrieve a movie with related details
  POST     `/movies`               Create a movie
  PUT      `/movies/:id`           Replace a movie record
  PATCH    `/movies/:id`           Partially update a movie
  DELETE   `/movies/:id`           Delete a movie and its related cast/reviews

#### Movie fields

  -----------------------------------------------------------------------
  Field                   Type                    Notes
  ----------------------- ----------------------- -----------------------
  `title`                 string                  Required when creating
                                                  or replacing

  `releaseYear`           number                  Release year; stored in
                                                  both `releaseYear` and
                                                  `releaseDate`

  `description`           string                  Defaults to an empty
                                                  string

  `imageUrl`              string                  Image URL

  `posterURL`             string                  Poster URL;
                                                  synchronized with
                                                  `imageUrl`

  `videoUrl`              string                  Video URL

  `receivedOscar`         boolean                 Defaults to `false`

  `genreId`               number                  Required; must refer to
                                                  an existing genre

  `directorId`            number                  Required; must refer to
                                                  an existing director

  `duration`              number                  Defaults to `0`

  `rating`                number                  Defaults to `1`;
                                                  accepted range is 1--10
  -----------------------------------------------------------------------

#### Create movie example

**POST** `/api/movies`

``` json
{
  "title": "Sample Movie",
  "releaseYear": 2025,
  "description": "A sample movie description.",
  "posterURL": "https://example.com/poster.jpg",
  "videoUrl": "",
  "receivedOscar": false,
  "genreId": 1,
  "directorId": 1,
  "duration": 120,
  "rating": 8
}
```

The `genreId` and `directorId` values must already exist in Firestore.
The API creates a numeric document ID and returns the created movie.

#### Movie details

**GET** `/api/movies/:id/details`

Returns the movie record together with: - `genre`: related genre record,
or `null`. - `director`: related director record, or `null`. - `cast`:
movie-actor records with their related actor information. - `reviews`:
reviews associated with the movie. - `averageRating`: average review
rating, rounded to one decimal place, or `null` if there are no reviews.

### 7.2 Genres

  Method   Endpoint        Description
  -------- --------------- ------------------------------------
  GET      `/genres`       Retrieve all genres
  GET      `/genres/:id`   Retrieve one genre
  POST     `/genres`       Create a genre
  PUT      `/genres/:id`   Replace a genre
  PATCH    `/genres/:id`   Partially update a genre
  DELETE   `/genres/:id`   Delete a genre if it is not in use

Fields:

  Field           Type     Required for POST/PUT
  --------------- -------- ------------------------------
  `genreName`     string   Yes
  `description`   string   No; defaults to empty string

Create example:

``` json
{
  "genreName": "Adventure",
  "description": "Adventure movies"
}
```

A genre cannot be deleted while a movie references its `genreId`.

### 7.3 Directors

  Method   Endpoint           Description
  -------- ------------------ ---------------------------------
  GET      `/directors`       Retrieve all directors
  GET      `/directors/:id`   Retrieve one director
  POST     `/directors`       Create a director
  PUT      `/directors/:id`   Replace a director
  PATCH    `/directors/:id`   Partially update a director
  DELETE   `/directors/:id`   Delete a director if not in use

Fields:

  Field           Type     Required for POST/PUT
  --------------- -------- -----------------------
  `firstName`     string   Yes
  `lastName`      string   Yes
  `nationality`   string   Yes
  `birthyear`     number   Yes

Create example:

``` json
{
  "firstName": "Alex",
  "lastName": "Director",
  "nationality": "Filipino",
  "birthyear": 1980
}
```

A director cannot be deleted while a movie references the director's ID.

### 7.4 Actors

  Method   Endpoint        Description
  -------- --------------- -------------------------------
  GET      `/actors`       Retrieve all actors
  GET      `/actors/:id`   Retrieve one actor
  POST     `/actors`       Create an actor
  PUT      `/actors/:id`   Replace an actor
  PATCH    `/actors/:id`   Partially update an actor
  DELETE   `/actors/:id`   Delete an actor if not in use

Fields:

  Field           Type     Required for POST/PUT
  --------------- -------- ------------------------------
  `firstName`     string   Yes
  `lastName`      string   Yes
  `nationality`   string   Yes
  `birthyear`     number   Yes
  `photoURL`      string   No; defaults to empty string

Create example:

``` json
{
  "firstName": "Juan",
  "lastName": "Dela Cruz",
  "nationality": "Filipino",
  "birthyear": 1995,
  "photoURL": "https://example.com/actor.jpg"
}
```

An actor cannot be deleted while a `movieActors` record references the
actor's ID.

### 7.5 Movie Actors

The `movieActors` collection connects movies and actors and stores the
character name played by an actor.

  Method   Endpoint             Description
  -------- -------------------- ---------------------------------------
  GET      `/movieActors`       Retrieve all movie-actor records
  GET      `/movieActors/:id`   Retrieve one movie-actor record
  POST     `/movieActors`       Create a movie-actor record
  PUT      `/movieActors/:id`   Replace a movie-actor record
  PATCH    `/movieActors/:id`   Partially update a movie-actor record
  DELETE   `/movieActors/:id`   Delete a movie-actor record

Fields:

  Field             Type     Required for POST/PUT
  ----------------- -------- --------------------------------------
  `movieId`         number   Yes; must refer to an existing movie
  `actorId`         number   Yes; must refer to an existing actor
  `characterName`   string   Yes

Create example:

``` json
{
  "movieId": 1,
  "actorId": 1,
  "characterName": "Main Character"
}
```

**Route naming:** The active `server.js` uses `/movieActors`
(camelCase), not `/movie-actors` (kebab-case).

### 7.6 Reviews

  Method   Endpoint         Description
  -------- ---------------- ---------------------------
  GET      `/reviews`       Retrieve all reviews
  GET      `/reviews/:id`   Retrieve one review
  POST     `/reviews`       Create a review
  PUT      `/reviews/:id`   Replace a review
  PATCH    `/reviews/:id`   Partially update a review
  DELETE   `/reviews/:id`   Delete a review

Fields:

  -----------------------------------------------------------------------
  Field                   Type                    Required for POST/PUT
  ----------------------- ----------------------- -----------------------
  `movieId`               number                  Yes; must refer to an
                                                  existing movie

  `reviewerName`          string                  Yes

  `rating`                number                  Yes; must be from 1 to
                                                  10

  `comment`               string                  Yes

  `reviewDate`            string                  Generated automatically
                                                  when a review is
                                                  created
  -----------------------------------------------------------------------

Create example:

``` json
{
  "movieId": 1,
  "reviewerName": "Alex",
  "rating": 9,
  "comment": "Great movie!"
}
```

The API automatically assigns `reviewDate` using the current date in
`YYYY-MM-DD` format when creating a review.

## 8. HTTP Methods Explained

  -----------------------------------------------------------------------
  Method                  Purpose                 Behavior
  ----------------------- ----------------------- -----------------------
  GET                     Read                    Retrieves records
                                                  without changing them

  POST                    Create                  Creates a new record
                                                  and assigns a numeric
                                                  ID

  PUT                     Replace                 Replaces the complete
                                                  record; required fields
                                                  must be supplied

  PATCH                   Partial update          Changes only the
                                                  supplied valid fields

  DELETE                  Delete                  Removes a record,
                                                  subject to relationship
                                                  rules
  -----------------------------------------------------------------------

For `PATCH`, send at least one valid field. The API rejects an update
with no valid fields.

## 9. Firestore Collections and Relationships

The active API uses these Firestore collections:

  Collection      Purpose
  --------------- ---------------------------------------------------
  `movies`        Stores movie information
  `genres`        Stores movie genres
  `directors`     Stores director information
  `actors`        Stores actor information
  `movieActors`   Links actors to movies and stores character names
  `reviews`       Stores movie reviews

Main relationships:

``` text
genres
  └── movies (genreId)

directors
  └── movies (directorId)

movies
  ├── movieActors (movieId)
  │     └── actors (actorId)
  └── reviews (movieId)
```

The API checks that referenced genre, director, movie, and actor records
exist when creating or updating relationship fields.

### Deletion behavior

-   A genre cannot be deleted if a movie still uses it.
-   A director cannot be deleted if a movie still uses it.
-   An actor cannot be deleted if a movie-actor record still uses it.
-   Deleting a movie also deletes its related `movieActors` and
    `reviews` records.

## 10. Validation and Error Responses

The active server validates request fields according to the collection
configuration.

Examples of validation rules: - String fields must contain text. -
Numeric fields must contain valid numbers. - Boolean fields must be
actual JSON booleans (`true` or `false`). - Required fields must be
supplied for POST and PUT. - Movie and relationship references must
exist. - Movie and review ratings must be between 1 and 10. - PATCH must
contain at least one valid field.

Common HTTP status codes:

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  `200 OK`                            Request completed successfully

  `201 Created`                       A record was created

  `400 Bad Request`                   Invalid input, missing fields, or
                                      blocked deletion

  `401 Unauthorized`                  Missing or invalid authentication
                                      token

  `403 Forbidden`                     Authenticated user is not the
                                      configured administrator

  `404 Not Found`                     Requested record does not exist

  `500 Internal Server Error`         Unexpected server or database error
  -----------------------------------------------------------------------

Example validation error:

``` json
{
  "errors": [
    "rating ay dapat 1 hanggang 10."
  ]
}
```

Example not-found response:

``` json
{
  "error": "Hindi nahanap"
}
```

## 11. Testing with Postman

The project includes this Postman collection:

``` text
postman/Zabella_Movies_API.postman_collection.json
```

### Import the collection

1.  Open Postman.
2.  Select **Import**.
3.  Choose the `Zabella_Movies_API.postman_collection.json` file.
4.  Set the collection's `baseUrl` variable to:

``` text
http://localhost:3000
```

5.  Start the API using `npm start`.
6.  Send a GET request to check that the API responds:

``` http
GET http://localhost:3000/api/movies
```

### Testing protected requests

1.  Send a POST request to `/api/auth/login` with the administrator
    email and password.
2.  Copy the returned `token`.
3.  Open the Authorization tab in Postman.
4.  Select **Bearer Token**.
5.  Paste the token.
6.  Send the POST, PUT, PATCH, or DELETE request.

### Recommended testing order

1.  GET genres and directors to check existing records.
2.  GET movies, actors, and reviews.
3.  Test login.
4.  Create a genre or director if needed.
5.  Create a movie using existing `genreId` and `directorId` values.
6.  Create an actor.
7.  Create a movie-actor relationship using existing movie and actor
    IDs.
8.  Create a review using an existing movie ID.
9.  Test GET movie details.
10. Test PATCH and PUT.
11. Test DELETE carefully, checking the relationship rules.

Use IDs that actually exist in your Firestore database. The sample ID
`1` in the Postman collection is only an example.

## 12. Important Implementation Notes

1.  **Active server file:** `package.json` uses `server.js` as its entry
    point.
2.  **Health check:** The included Postman collection and
    `README_POSTMAN.md` mention `GET /health`, but the active
    `server.js` shown in this project does not define a `/health`
    endpoint. Use `GET /` or a collection GET endpoint to check whether
    the server responds, or add a health route to the server.
3.  **Movie-actor URL:** The active server uses `/movieActors`, while
    the README describes `/movie-actors`. Use `/movieActors` with the
    current active code.
4.  **Environment variables:** The active server reads `PORT`, but
    directly imports `serviceAccountKey.json`; the `.env.example`
    credential setting is not wired into this entry point.
5.  **Frontend integration:** The project README says the existing React
    app still accesses Firestore directly. The API being available does
    not automatically migrate the frontend to HTTP requests.
6.  **CORS:** The active server currently enables CORS using `cors()`
    with default options.
7.  **Numeric IDs:** The active CRUD helper generates numeric document
    IDs for new records.

## 13. Security Recommendations

-   Do not publish Firebase service-account JSON files.
-   Do not include passwords or ID tokens in source control.
-   Keep administrator account configuration private and controlled.
-   Use HTTPS when deploying the API publicly.
-   Restrict CORS to trusted frontend origins in production.
-   Validate and authorize every write operation.
-   If credentials were exposed in an archive or repository, rotate the
    affected credentials.
-   Store secrets in a secure environment or secret manager rather than
    hardcoding them.

## 14. Conclusion

The Zabella Movies API provides a backend interface for managing movie
information using Express.js and Firebase Cloud Firestore. It organizes
data into six collections and supports CRUD operations, Firebase
Authentication for administrator write access, relationship validation,
and a detailed movie endpoint that combines related records.

The API can be tested using the included Postman collection. For the
current implementation, use the active route names and authentication
behavior described in this document.
