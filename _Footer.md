**Overview**
* Our database technology that we are using is Mongodb
* Mongoose is the api we are using to bind Monodb and Javascript
* Mongodb Compass was used for local database hosting and Mongodb Atlas is our cloud database technology
* Faker.js was used for creating `students` and `instructors`


**Aggregations**
* SUM of each SO Score by CourseInstance - This aggregation takes a `courseInstance: ObjectId` as a parameter to find that particular `courseInstance`. It then fetchs the `score` and `studentOutcomeNumber` from `assessments`, matching the documents by `students` and `studentWorkProjects`. Another fetch is done to match `studentOutcome: ObjectId` with a `studentOutcome: number`. The aggregation returns the each `studentOutcome: number`, each `score`, and the total number of each `score` for each `studentOutcome: number`.