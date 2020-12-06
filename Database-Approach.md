**Overview**
* We are using the default Mongoose poolSize of 5 for maximum open sockets. [Reference here](https://mongoosejs.com/docs/connections.html)
* Our database technology that we are using is Mongodb
* Mongoose is the api we are using to bind Monodb and Javascript
* Mongodb Compass was used for local database hosting and Mongodb Atlas is our cloud database technology
* Faker.js was used for creating `students` and `instructors`


**Aggregations**
* SUM of each SO Score by CourseInstance - This aggregation takes a `courseInstance: ObjectId` as a parameter to find that particular `courseInstance`. It then fetchs the `score` and `studentOutcomeNumber` from `assessments`, matching the documents by `students` and `studentWorkProjects`. Another fetch is done to match `studentOutcome: ObjectId` with a `studentOutcome: number`. The aggregation returns the each `studentOutcome: number`, each `score`, and the total number of each `score` for each `studentOutcome: number`.

* Overall SO Score for each Student by CourseInstance -  This aggregation takes a `courseInstance: ObjectId` as a parameter to find that particular `courseInstance`.  It then fetchs the `score` and `studentOutcomeNumber` from `assessments`, matching the documents by `students` and `studentWorkProjects`. Then fethcs the `name` of each `student` and `number` of each `studentOutcome`. It returns each `student: name` and the overall average score from each students `assesments`.

* Dasboard - All Instructors - This takes in no parameters. The name of each `semester: {year, term}`and the `studentOutcome: number` are fetched. It returns the `studentOutcome: number`, `semester: {year, term}`, and the average `score` of the `studentOutcome` for that `semester`

* Dashboard - One Instructor - This takes in an`instructor: ObjectId`.The name of each `semester: {year, term}`and the `studentOutcome: number` are fetched. It returns the `studentOutcome: number`, `semester: {year, term}`, and the average `score` of the `studentOutcome` for that `semester`for the `instructor` chosen.

* SWP SO Scores by CourseInstance -  This agrregation takes in a `courseInstance: ObjectId`. It fetchs the `studentWorkProject: name` along with the `score` and `studentOutcome: number` matching each `student` and `studentWorkProject`. It then groups all documents together by `studentWorkProject: name`and `studentOutcome: number`, returning the `studentWorkProject: name`, `studentOutcome: number` and average `score` for each `studentWorkProject`.

* SO Scores All Course Levels by Semester -  This takes in `semester: ObjectId`. It comapares all `course: number` and labels each accordingly to its course level, ie. 1000, 2000, etc. A fetch is done to acquire  `studentWorkProject: name` along with the `score` and `studentOutcome: number` matching each `student` and `studentWorkProject`. The documents are grouped by `studentOutcome: number`. A return of the `studentOutcome: number` and its average score is the final result.

* SO Scores All Courses by Semester -  This also takes in `semester: ObjectId` as a parameter. A fetch is done to acquire  `studentWorkProject: name` along with the `score` and `studentOutcome: number` matching each `student` and `studentWorkProject`. Results are grouped by `courseInstance`. The returned information is `coure: title`, `studentOutcome: number`, and the average `score` for two combined.

* SO Scores All Instructors by Semester -  This also takes in `semester: ObjectId` as a parameter. A fetch is done to acquire  `studentWorkProject: name` along with the `score` and `studentOutcome: number` matching each `student` and `studentWorkProject`. Results are grouped by `instructor`. The returned information is `instructor: name`, `studentOutcome: number`, and the average `score` for two combined.
