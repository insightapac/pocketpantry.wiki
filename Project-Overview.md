# Welcome to OzHarvest Pocket Pantry

OzHarvest Pocket Pantry is an Open Source project created under MIT license, originally started by Insight Enterprises Pty Ltd (Australia). 

## About Pocket Pantry

Pocket Pantry aims to helps you reduce food waste and save money, by applying the OzHarvest "Look, Buy, Store, Cook" methodology to how you shop, store and cook food.

The idea is that the Pocket Pantry creates a virtual pantry of all of your consumables, both perishable and non-perishable, manages shopping lists and knows when your perishable items are about to expire and alerts you to consume or share them. 

## Why reduce food waste?

By reducing food waste in the households, we can together help tackle a 10 Billion Dollar yearly problem to the Australian economy alone. Food waste not only hits each of our pockets, but also creates a significant burden on our landfills and releases harmful greenhouse emissions.

## How to get started with this project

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