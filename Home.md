# Welcome to OzHarvest Pocket Pantry

OzHarvest Pocket Pantry is an Open Source project created under MIT license, originally started by Insight Enterprises Pty Ltd (Australia). 

**Did you know that 1/3rd of world's food is wasted?**

Wasting food, wastes everything:
* Water
* Land
* Energy
* Labour
* Money
* Love

Fight food waste at home by getting into good food saving habits when you **look, buy, store and cook**.

## About Pocket Pantry

Pocket Pantry aims to helps you reduce food waste and save money, by applying the OzHarvest **"Look, Buy, Store, Cook"** methodology to how you shop, store and cook food.

The idea is that the Pocket Pantry creates a virtual pantry of all of your consumables, both perishable and non-perishable, manages shopping lists and knows when your perishable items are about to expire and alerts you to consume or share them. 

## Why reduce food waste?

By reducing food waste in the households, we can together help tackle a 10 Billion Dollar yearly problem to the Australian economy alone. Food waste not only hits each of our pockets, but also creates a significant burden on our landfills and releases harmful greenhouse emissions.

[Watch the environmental Impact of Food Waste - YouTube Video](https://youtu.be/EycALTEXrC8)

# How to get started with this project

This project is made out of:
* Ionic based Mobile Application, built for iOS and Android using Cordova
* Customer Identity and Access Management (CIAM) module based on Azure B2C Service
* Micro-services based services layer with Microsoft Azure API Management and Azure Kubernetes Services (AKS)
* Azure Computer Vision based Receipt Image recognition
* AzureML for receipt item data enrichment, predicted expiry data and fuzzy item matching 
* Event Grid based data bus to an Azure DataBricks based Structured Streaming Ingestion
* Azure DataBricks based Raw to Enriched Data Transformation process
* Azure Data Lake Store based Data Lake for long term anonymised storage for Data Science
* Azure DataBricks Notebooks for Data Science workloads

# How can I help?

Review the [Project Backlog](https://github.com/insightapac/pocketpantry/projects/1) for features needing to be completed, feel free to contribute backlog items and new features, clone the part of the repository that you'd like to get working on and get stuck in!

The project has a "Development" and "Production" back-end running on an Insight Enterprises sponsored Azure Subscription, which has limited access to authorised users for security and cost management purposes. However, if you contribute code to the back-end projects - we have setup a review, approval and CI/CD pipeline to get new features deployed to the backend as well.

Probably the easiest to contribute to is the Ionic based Mobile Application, all you need to know is a bit of AngularJS/HTML to get stuck into the Ionic framework!

Each component has a dedicated wiki page, which is (ideally) kept up to date. If you contribute a feature, please update the wiki as well!

The Architecture page tries to capture the Logical and Physical architecture of the project so you can get your head around easily and find the best place to contribute!