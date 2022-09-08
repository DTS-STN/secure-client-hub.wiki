# AEM Adaptor Micro Service ![review status](https://img.shields.io/badge/Status-Being%20Reviewed-yellow)

Authors: Thomas Dacey

Reviewers: TBD...

## Overview  

The purpose of this document is to discover efficiencies using AEM (Adobe Experience Manager) as a CMS (Content Management System). The concept is to design a micro service as an adaptor for teams using AEM. The service is designed to be tech agnostic, increase AEM performance, map JSON response formatting, assist in fragment versioning and decouple AEM logic.

## Context

Within DTS (Digital Transformation Services) multiple applications are using AEM for its headless CMS. Each application is required to build and maintain logic for querying data from AEM. While DTS makes a good effort to standardise our solutions we run into issues of maintaining similar code and 

## Goals and Non-Goals 

### Goals 

* AEM requests cached increasing response times from one second to ~30ms
* AEM responses mapped to better JSON formatting
* GraphQL logic decoupled from front end applications by implementing within the service
* Consistent constants dictionary available for DTS applications
* Fragment paths updated in single application

### Non-Goals 

* The solution is not to replace AEM
* To enforce this service on applications using AEM as it is optional

## Milestones 

What are the high level checkpoints and when do we want to achieve them 

`Start Date: September 14th 2022`

```
Milestone 1 - Ability to respond with a mapped Service Canada Labs home fragment - September 14th 2022 (Image of first MVP below)
Milestone 2 - [ goal ] [date]
.
.
.
```

Milestone 1 image
![image](https://user-images.githubusercontent.com/69208837/189138260-e88353ef-c55f-448c-b8bd-7f3117cee802.png)

`End Date: TBD`

## Existing Solution 

The existing solution is split up amongst DTS front end applications displaying AEM content. Each application is maintaining their own GraphQL Client and handling the data as needed.

## Proposed Solution 

The proposed solution is to build AEM Adaptor Micro Service that will handle common functionality between applications. The application is an API enabling it to be tech agnostic suiting the needs of multiple applications. The logic is described in the image below along with a few preliminary endpoints. New endpoints can be added and should maintained by the applications using them.
![image](https://user-images.githubusercontent.com/69208837/189135871-d505ddaa-7097-4d98-9a83-28c675328688.png)

## Testability, Monitoring and Alerting 

The solution will have automated unit and e2e testing within the GitHub repository on pull request. In production TeamCity will ensure the application is running and deployed.

## Additional Impacts
 
* None as of writing this document

## Open Questions 

* What API framework will be used?
* What GraphQL Client will be used?
* What strategy will be taken to cache the content?
