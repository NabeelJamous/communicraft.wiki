# API's.
Our project is a [RESTful API](https://aws.amazon.com/what-is/restful-api/), the project has 23 API's that you can use to enjoy our feautres which will be explained.

### **_IMPORTANT: Please check this link which will direct you to our Postman API full documenation of the project, it explains all the API's and organizes them into collections_**      
###         --------------------------->[CommuniCraft API Documentation](https://documenter.getpostman.com/view/33019088/2sA35JzKUS)<-------------------------


# Project Library
We have a project table in our database, that has a project id, project name, available team size, crafts required for this project, a list of the craftsmen working on this project, number of tasks for this project, the level of skill required for this project (**_BEGINNER, AMATEUR , PROFESSIONAL_**) and a flag to indicate whether this project is finished or not. Admins can add projects to the systems and users can filter the projects and retrieve projects by their name, level of skill, finished or not.

# User Profiles
Users can create profiles by providing their unique username and email, password and roles (_**ADMIN,CRAFTSMAN,BUYER**_). 
* If the user is a craftsman then they will have to add their craft and level of skill.
* Each role gives you special and authorized access to specific features.

# Skill Matching
Our project provides a fair skill matching, users can retrieve the projects that match their level of skill so they can join them, they cannot join a project with a higher skill level.

# Collaborative Planning
Every project has a leader, which is assigned by an admin, leaders can create tasks and assign them to the team members that joined the project prior, team members can announce when they finish their tasks by setting the is finished flag to 1.
Note that everytime a craftsmen joins a project, the available team size is decremnted by 1, once it hits 0, it becomes full and no other users can join.

# Resource Sharing
craftsmen can share materials between eachother, they can add materials, and list materials available for renting, when a material is being rented its owned by the renter and it won't be available until that user is done with it.

# Showcase and Sharing
Every time a member of a project finishes their tasks, the number of tasks decrement by 1, when it becomes 0, the project becomes finished.
Users with the role "BUYER" can retrieve all finished projects and then can invest or buy these finished projects.


