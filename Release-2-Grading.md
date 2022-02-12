# Marking scheme from course outline for Release #2

- **Agile Planning** 
  - (Each release consists of 3 Sprints and each Sprint is 3-week long. For each Sprint you will include the Sprint summary, burndown chart and retrospective. All actions in the retrospective should be justified based on your experiences from the previous sprints. You must use an Agile planning software, such as ZenHub or JIRA, which provides a Board and Agile metrics, and you must provide access to the instructor): 2 points

- **Software Architecture** 
  - (Discuss about the source code implementation of your design patterns and how you extended these patterns over time as new requirements were implemented): 2 points

- **Unit/System Testing Report**
  - (Unit test coverage report for the current release, Record automated System/UI tests as shown in https://github.com/RGPosadas/WayFinder/wiki/Acceptance-Tests-GIFs): 3 points

- **Usability/Performance testing**
  - (Develop code in your app or use tools for collecting user session recordings. If your software does not have UI, but it is a service, you can record service logs using logging libraries, and perform Load and Stress testing. Analyze the collected data to find ways to improve the UI experience or service performance): 5 points

- **Issue Tracker**
  - (Create bug reports with replication steps, screenshots, links to the commits fixing the bug for traceability, links to commits updating tests to cover the reported bug. All issues related to bugs should be tagged with “bug” label, issues related to performance should be tagged with “performance” label): 3 points

- **Refactoring activity**
  - (List the commits and pull requests in which refactoring took place. The commits and pull requests should explicitly mention/discuss/motivate the type(s) of refactoring. The complete list of refactoring types is available at https://refactoring.com/catalog/): 4 points

- **Code reviewing**
  - (All features will be contributed in the form of pull requests. Each pull request will have assigned code reviewers and discussions between the reviewers and authors about potential improvements related to code/design quality): 4 points

- **Code Quality and Security Report**
  - (Software metrics [size, duplication, documentation, complexity, coupling, cohesion] evolution, Report the technical debt, security vulnerabilities, and code convention violations for the current release. List the commits and pull requests in which technical debt, security vulnerabilities, and code convention violations have been addressed. The commits and pull requests should explicitly mention/discuss/motivate the type(s) of technical debt addressed): 3 points

- **Presentation to the Instructor**
  - (punctuality, content coverage as requested, preparation for delivering the presentation, coordination among multiple presenters, presentation skills, addressing comments/questions): 4 points

***
# Marking for Release #2

- **Agile Planning [2/2 points]**
  - You had 3 very well planned and executed sprints, with very few incomplete users stories pushed to the next sprint.

- **Software Architecture [1/2 points] +1 for UI**
  - API diagram was added. The ER diagram was also updated. I didn’t find any discussion about the implementation/extension of design patterns. There are REST API design patterns and best practices.
  - There was a lot of work in re-designing the UI, and also Figma was used. +1

- **Unit/System Testing Report [3/3 points]**
  - You increased significantly fronted test code coverage and maintained very high test code coverage for the backend. You added a wiki page for your end-to-end tests, but the recorded gifs are not visible.
  - The videos are stored in https://github.com/Pyxsys/ttg-healthcheck/tree/main/cypress/videos/end-to-end

- **Usability/Performance testing [4/5 points]**
  - Apart from this link
https://github.com/Pyxsys/ttg-healthcheck/blob/main/loadTests/Reports/DevicesLoadTest/Aggregate%20Graph.png
I could not find any other information on your report, information about the loads, a discussion of the results, plans for improvements.
  - Based on the questions you answered in our meeting:
    - Load testing was done with Cypress and Lighthouse.
    - Maximum load was set to 30 concurrent users. The stakeholder asked for a max of 100 concurrent users.
    - The results are acceptable by the stakeholder.

- **Issue Tracker [3/3 points]**
   - 4 bugs were reported and fixed in the release. All were fairly well documented. Issue is made only if a bug is discovered in the master branch.

- **Refactoring activity [4/4 points]**
 - Extensive work on refactoring with many different refactoring types practised. The links points directly to the refactored code.

- **Code reviewing [3.5/4 points]**
  - All introduced code smells, security issues are fixed within the pull request. 
  - https://github.com/Pyxsys/ttg-healthcheck/pull/187 
  - There was not so much discussion about improving code quality on specific code snippets.

- **Code Quality and Security Report [2.5/3 points]**
  - I made a comment for the previous release, which was not addressed. “Please include a table with the metric values, in which each column corresponds to a Sprint, so that I can easily get all information”
  - There was a lot of effort to address code smells, duplication and technical debt. Excellent use of SonarCloud.

- **Presentation to the Instructor [4/4 points]**
  - Punctuality: Started on time. Finished in 18 minutes.
  - content coverage as requested: Explained the completed user stories in detail. Real-time updates was the most challenging feature. The release retrospective was very thorough. Everything was covered in detail.
  - preparation for delivering the presentation: Fairly well prepared.
  - coordination among multiple presenters: N/A
  - presentation skills: Very good presentation skills
  - addressing comments/questions: Answered well the questions.


***

### **Total: [28/30]**
