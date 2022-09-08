# AEM Adaptor Micro Service ![draft status](https://img.shields.io/badge/Status-Draft-red)

Authors: Thomas Dacey

Reviewers: TBD...

## Overview  

The purpose of this document is to discover efficiencies using AEM (Adobe Experience Manager) as a CMS (Content Management System). The concept is to design a micro service as an adaptor for teams using AEM. The service is designed to be tech agnostic, increase AEM performance, map JSON response formatting, assist in fragment versioning and decouple AEM logic.

## Context

A description of the problem trying to be solved. This is a good place to include the related user story and explain why this solution is necessary
Within DTS multiple applications are using AEM for its headless CMS. Each application is required to build and maintain logic for querying data from AEM. While DTS makes a good effort to standardise our solutions we run into issues of maintaining similar code and 

## Goals and Non-Goals 

### Goals 

* describe the desired user impacts of the solution and what you want it to achieve from different user perspectives
* describe how you will measure success

### Non-Goals 

* describe what this solution is not trying to achieve and what will not be fixed or implemented by this solution 


## Milestones 

What are the high level checkpoints and when do we want to achieve them 

`Start Date: [ some date ]`

```
Milestone 1 - [ goal ] [date]
Milestone 2 - [ goal ] [date]
.
.
.
```

`End Date: [ some date ]`

## Existing Solution 

If there is an existing solution what is it, why does it need to be changed ( maybe illustrate problems through a diagram ) ... link to the old design doc if necessary 

## Proposed Solution 

Technical Architecture section... describe in technical details the new solution and how it will solve the outline problems. Be detailed here... diagrams are always an asset. A developer should be able to read this section and understand what they need to do while you not being there

## Testability, Monitoring and Alerting 

How will this solution be tested, once in production how will things be supported and how alerts will be sent out when things go wrong

## Additional Impacts
 
examples:
* Will this require an increase resources ( Devs, DevOps ect )
* Any security implications ? 
* Does this need to be communicated in any way to effected stakeholders ? 


## Open Questions 

Any open questions that can't be currently addressed

