# Marking scheme from course outline for Release #1

- **User Stories Backlog** 
  - (You should create user stories for all requirements. Before the beginning of each Sprint you will plan the user stories to be completed and estimate their user story points using planning poker): **3 points**

- **Agile Planning** 
  - (Each release consists of 3 Sprints and each Sprint is 3-week long. For each Sprint you will include the Sprint summary, burndown chart and retrospective. All actions in the retrospective should be justified based on your experiences from the previous sprints. You must use an Agile planning software, such as ZenHub or JIRA, which provides a Board and Agile metrics, and you must provide access to the instructor): **2 points**

- **Software Architecture** 
  - (Domain Model, Component Diagram, Class Diagram, ER Model, analysis of external libraries, justification of design patterns): **4 points**

- **UI Prototypes** 
  - (Mockups linked to each user story, all mockups will be annotated to explain the functionality of buttons/inputs/outputs, Persona descriptions, UI variations based on the personas, show updates to the UI mockups after receiving feedback from the product owner): **5 points**

- **Unit/System Testing Report** 
  - (Unit test coverage report for the current release, Record automated System/UI tests as shown in https://github.com/RGPosadas/WayFinder/wiki/Acceptance-Tests-GIFs): **3 points**

- **Issue Tracker** 
  - (Create bug reports with replication steps, screenshots, links to the commits fixing the bug for traceability, links to commits updating tests to cover the reported bug. All issues related to bugs should be tagged with “bug” label, issues related to performance should be tagged with “performance” label): **2 points**

- **Refactoring activity** 
  - (List the commits and pull requests in which refactoring took place. The commits and pull requests should explicitly mention/discuss/motivate the type(s) of refactoring. The complete list of refactoring types is available at https://refactoring.com/catalog/): **2 points**

- **Code reviewing** 
  - (All features will be contributed in the form of pull requests. Each pull request will have assigned code reviewers and discussions between the reviewers and authors about potential improvements related to code/design quality): **3 points**

- **Code Quality and Security Report**
  - (Software metrics [size, duplication, documentation, complexity, coupling, cohesion] evolution, Report the technical debt, security vulnerabilities, and code convention violations for the current release. List the commits and pull requests in which technical debt, security vulnerabilities, and code convention violations have been addressed. The commits and pull requests should explicitly mention/discuss/motivate the type(s) of technical debt addressed): **3 points**

- **Presentation to the Instructor** 
  - (punctuality, content coverage as requested, preparation for delivering the presentation, coordination among multiple presenters, presentation skills, addressing comments/questions): **3 points**

- **User Stories Backlog** **[3/3 points]**
  - The Backlog is complete. The IDs used in the report match the IDs used on ZenHub. A single duplicate user story has been already removed. Excellent work.

- **Agile Planning [1.5/2 points]**
  - The first Sprint was a project setup Sprint. All tasks were successfully completed. For the second Sprint 6 user stories were pushed to the next one. However, the burndown chart shows all tasks completed. Please take the screenshot of the burndown chart before moving the incomplete user stories to the next Sprint. For the third Sprint only 3 user stories were pushed to next one. This shows some improvement in your planning. I highly recommend to label the “As a systems engineer” stories as [Developer story] in order to distinguish them from the actual [User story] related with features of the app.

- **Software Architecture [3/4 points]**
  - All architecture/design diagrams are present in the report (+sequence diagrams for the Daemon). I am not sure if the Class Diagram applies to your app. It seems your solution does not need object oriented design.
  - In my instructions it was clear “If your design does not follow OOP, you will present the diagrams appropriate for your architecture, e.g., Microservice Architecture diagram, RESTful API diagram with Swagger [https://github.com/nrekretep/pikturr], and discuss the relevant patterns you used for microservice or RESTful API design)”
  - The analysis of relevant patterns and external libraries is fairly good.

- **UI Prototypes [3/5 points]**
  - The mockups are not linked to user stories **[-0.5]**. 
  - Although the UIs look very straightforward, some menu options using icons are not annotated **[-0.5]**. 
  - The personas have differences in their attribute scales, which shows you did a good analysis of the potential users of your app. However, it is not clear how the mockups address these differences **[-0.5]**. 
  - It seems this is not the complete list of mockups covering all user stories. **[-1]**
  - The flow between the mockups is missing. Consider using figma. **[-0.5]**
  - Bonus marks for using both wireframes and mockups **[+1]**. 
  - Overall, the UI prototypes are very polished and have a clean design.

- **Unit/System Testing Report [1.5/3 points]**
  - You forgot to update some missing numbers for Sprint #3. “with X test suites and X tests within them”
  - Excellent test code coverage on the backend. The frontend has almost zero coverage. **[-0.5]**
  - No Selenium system tests developed yet. **[-1]**

- **Issue Tracker [2/2 points]**
  - You were very active in reporting bugs. I was happy to see all bug reports followed the same template with reproduction steps, links to relevant issues, screenshots, etc. Great job.

- **Refactoring activity [2/2 points]**
  - Excellent work on extracting functionality to new functions, and reducing code complexity. I am impressed from your thorough refactoring work!
https://github.com/Pyxsys/ttg-healthcheck/commit/52f56069e7c220c5b547dbe8d3699b5bef134fb7#diff-25fc769fbc37b5a055eb8bb11503872f545c21e4b606040633ec225ea605d13fL58-R58
https://github.com/Pyxsys/ttg-healthcheck/pull/133/commits/533b5ff6a54e6a48c2d437ae1ca7c9bf61dfcba9#diff-c56e7cfe00d817bfddd0f8ef5905c99b72b1a81f8511d905cde948e35fac9577R1-R87

- **Code reviewing [3/3 points]**
  - This is a great example of pull request discussion about design and code quality, where specific code snippets are discussed about potential improvements. I would like all future pull requests to be discussed in this way.
https://github.com/Pyxsys/ttg-healthcheck/pull/132

- **Code Quality and Security Report [3/3 points]**
  - Please include a table with the metric values, in which each column corresponds to a Sprint, so that I can easily get all information. It’s awesome that you added SonarCloud reports in your CI pipeline. And it’s great to see all the actions you took to address code smells and security vulnerabilities, and reduce duplication. Excellent work!

- **Presentation to the Instructor [1.5/3 points]**
  - **Punctuality**: Went over the available time (around 40+ minutes). The presentation was not rehearsed to have a feeling of the time needed. Switching from slides to source code to PDF files to GitHub does not help to have a good flow.
  - **content coverage as requested**: detailed presentation of completed user stories. The patterns were explained from the documentation report. The team dedicated a lot of time for explaining the structure of the project and the patterns in the source code, as part of the architecture.
  - **preparation for delivering the presentation**: all team members were well prepared.
  - **coordination among multiple presenters**: Fairly good coordination. Derek’s microphone has some noise. James was not right away available when it was time to present.
  - **presentation skills**: Adam would help to have some notes about what you want to talk about, as sometimes it seems he is looking for words. Sacha and James have very good presentation skills.
  - **addressing comments/questions**: Most questions were well addressed.
I noticed you use forEach() in your Javascript code, but you have if statement check, instead of the functional filter()


***

### **Total: [23.5/30]**
