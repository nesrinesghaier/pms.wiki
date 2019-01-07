## Project: 
GET:
    pms-global-web/core-resources/project => get all projects
    pms-global-web/core-resources/project/{id} => get project by id 
    pms-global-web/core-resources/project/{id}/resources => get project's resources with the given id
    pms-global-web/core-resources/project/{id}/backlogItems

POST:  
    pms-global-web/core-resources/project => post a project

PUT:
    pms-global-web/core-resources/project => update a project

DELETE:
    pms-global-web/core-resources/project/{id} => delete project with given id

## User:
GET:
    pms-global-web/core-resources/user => get all users
    pms-global-web/core-resources/user/{id} => get user by id
    pms-global-web/core-resources/user/{id}/resources => get given user's resources

POST:
    pms-global-web/core-resources/user => post a user

PUT:
    pms-global-web/core-resources/user => update a user

DELETE:
    pms-global-web/core-resources/user/{id} => delete user with given id
    
## Task:
GET:
    pms-global-web/core-resources/task => get all tasks
    pms-global-web/core-resources/task/{id} => get task by id
    pms-global-web/core-resources/task/{id}/consumptions => get given task's consumptions
    pms-global-web/core-resources/task/{id}/dependencies => get given task's dependencies

POST:
    pms-global-web/core-resources/task/{storyId} => post a task in the story with the given id 
    pms-global-web/core-resources/task/addDependency => add a task dependency

PUT:
    pms-global-web/core-resources/task => update a task

DELETE:
    pms-global-web/core-resources/task/{id} => delete task with given id
    

## TaskConsumption:
GET:
    pms-global-web/core-resources/taskconsumption => get all taskConsumptions
    pms-global-web/core-resources/taskconsumption/{id} => get taskConsumption by id

POST:
    pms-global-web/core-resources/taskconsumption/{taskId}/{resourceId} => post a taskConsumption to the task and the resource given by their ids

PUT:
    pms-global-web/core-resources/taskconsumption => update a taskConsumption

DELETE:
    pms-global-web/core-resources/taskconsumption/{id} => delete taskConsumption with given id

## Story:
GET:
    pms-global-web/core-resources/story => get all stories
    pms-global-web/core-resources/story/{id} => get story by id
    pms-global-web/core-resources/story/{id}/tasks => get all tasks of the given story's id

POST:
    pms-global-web/core-resources/story/{backlogItemId} => post a story to the given backlogItem's id
PUT:
    pms-global-web/core-resources/story => update a story

DELETE:
    pms-global-web/core-resources/story/{id} => delete story with given id

## Resource:
GET:
    pms-global-web/core-resources/resource => get all resources
    pms-global-web/core-resources/resource/{id} => get resource by id
    pms-global-web/core-resources/resource/{id}/consumptions => get all consumptions of the given resource's id

POST:
    pms-global-web/core-resources/resource/{userId}/{projectId} => post a resource to the given user and project ids
PUT:
    pms-global-web/core-resources/resource => update a resource

DELETE:
    pms-global-web/core-resources/resource/{id} => delete resource with given id

## ProductBacklogItem:
GET:
    pms-global-web/core-resources/backlogitem => get all backlogitems
    pms-global-web/core-resources/backlogitem/{id} => get backlogitem by id
    pms-global-web/core-resources/backlogitem/{id}/stories => get all stories of the given backlogitem's id
    pms-global-web/core-resources/backlogitem/{id}/dependencies => get all dependencies of the given backlogitem's id

POST:
    pms-global-web/core-resources/backlogitem/{projectId} => post a backlogitem to the given project's id
    pms-global-web/core-resources/backlogitem/addDependency => add a backlogitem dependency
PUT:
    pms-global-web/core-resources/backlogitem => update a backlogitem

DELETE:
    pms-global-web/core-resources/backlogitem/{id} => delete backlogitem with given id

