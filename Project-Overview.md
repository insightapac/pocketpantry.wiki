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