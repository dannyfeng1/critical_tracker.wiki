# Backend Routes
**HTML**  
* `GET /StaticPagesController#root`
  
**API Endpoints**  

`users`  
* `GET /api/users` - returns user information
* `POST /api/users` - signs up user

`session`  
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`projects`  
* `GET /api/projects/:id` - returns project information
* `POST /api/projects/` - creates a new project
* `PATCH /api/projects/:id` - updates project information
* `DELETE /api/projects/:id` - deletes a project and its stories

`stories`  
* `GET /api/stories/:id` - returns story information
* `POST /api/story/:id` - creates a new story
* `PATCH /api/story/:id` - edits a story 
* `DELETE /api/stories/:id` - deletes a story

# Frontend Routes
While signed out, the page will render the following:  
* `Root`
  * `App`
    * `SignUp`
    * `LogIn`

Once signed in, the page will render:  
* `Dashboard`
* `CreateProject`
* `MyProjects`
  * `Projects`  

The following will render once a project has been selected or created:  
* `projects/:projectId`
  * `Sidebar`
  * `CurrentTasks`
    * `StoriesIndexCurrent`
  * `BackLog`
    * `StoriesIndexBacklog`
  * `Icebox`
    * `StoriesIndexIced`  

Within the CurrentTasks, Backlog, and Icebox containers, these will render based on user input:  
* `projects/:projectId/stories/:id`
  * `StoryShow`
* `projects/:projectId/stories/:id/new`
  * `StoryFormCreate`
* `projects/:projectId/stories/:id/edit`
  * `StoryFormUpdate`