# What the CLI provides

The API-Manager CLI can either be used by the API-Service provider directly to control the API-Management platform without the need to use the Web-UI. It also helps to simplify the DevOps experience when using Axway API-Manager Version 7.x as it can be integrated into a CI/CD pipeline.    
For entities, such as APIs, Applications it basically provides the ability to declare a "__desired__" state, which will be replicated into the API-Manager to become the __actual__ state.  

To achieve this the tool compares the __desired__- with the __actual__-state and performs all necessary actions, using the API-Manager REST-API, to replicate the desired state into the API-Manager. 
Also it supports basic administrative task, such as approving an API, deleting an application or display organizations.  

To get an overview how this works you may watch this 6 minutes video:  
[![API-Management CLI](https://img.youtube.com/vi/GWAm1VxKUgo/2.jpg)](https://www.youtube.com/watch?v=GWAm1VxKUgo)


## Concepts and motivation

### Seamless integration
The API Management CLI brings together what belongs together. Through the concept of desired vs. actual state and the fully automated replication of changes, it is possible to easily integrate corresponding definitions, such as OpenAPI specifications from different tools. So it may also be desired that the list of applications comes from a third party system.

### Staging
Typically, customers run the Axway API management solution with different stages or environments (cloud, on-premise), etc. Since the corresponding entities (APIs, applications) are stored as code, they can be easily deployed on different stages.
Learn more about the staging concept the API-Management CLI provides. [Staging-Concept](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/4.-Staging-Concept)

### Automation 
Only if APIs are deployed efficiently and through a controlled workflow they can be updated regularly right from the very first version, which might be only the API-Design or a Mock. This workflow should be repeatable and include unit and integration tests. Therefore the API management solution should be integrated into a CI/CD pipeline.

## Get started
To get started with the Axway API-Management CLI read more: [How to get started](https://github.com/Axway-API-Management-Plus/apim-cli/wiki/1.-How-to-get-started)

# Supported commands
## APIs 
| Command       | Comment | 
| :---        | :---  |
|**import**|Replicates an API into the API-Manager |  
|**export**|Exports one or more APIs from a running API-Manager |  

## Applications
| Command       | Comment | 
| :---        | :---  |
|**import**|Replicates an application into the API-Manager |  
|**export**|Exports one or more applications from a running API-Manager | 

# More information

[Control environments](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/5.-Environment-property-files) - Make use of Environment-Files to control configuration of different stages/environments.

[Integrate with Jenkins](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/9.-Jenkins-Integration-with-GitHub-&-Bitbucket) - Use Jenkins in combination with Bitbucket/GitHub to automate your pipeline.

[Additional information](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/7.-Misc) some additional information. How to debug, some kind of roadmap, Integration with Stoplight

[Generate reports of your API-Manager registry](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/8.-API-Manager-Report-tool) - For instance understand which Custom-Policies are used by which APIs.