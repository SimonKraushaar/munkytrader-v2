# Project Overview

A re-write of the MunkyTrader automated scripting trading and scalping plaform. The initial project was designed as a prototype to understand the user requirements but had the following flaws/missing features. 

the original application contained the following features: 

1. Tradingview  Webhook integration to run a script within the system 
2. Backend script executer in NodeJS
3. Front end React / Typescript front end console.
4. Scripting engine and IDE built into the console with simple debugging and logging on the front end.
5. Scripting executed on the backend  - Always up event driven ( Tradingview Webhooks )  
6. Audio / visual alert functionality
7. Integration with the IG.com Trading API to manage and place trades via the scripts. 
8. Settings and configuration for a single user only 
9. A "Matrix" - Button grid that allowed both execution of a given script with params, and visual / enable control of buttons via scripts. ( disable / enable trading under specific conditions for instance) 
10. single User login and whitelist IP security feature. 
11. Logging console with requests / responses, script executions etc to identify security or scripting issues. with filtering etc.
12. Script and user settings stored in insecure backend JSON files. 
13. Script scheduler. 
14. Simple trading journal. 

In order to productised the solution there are some significant changes that need to be made to market and provide the product to a live user base. 


## Single User

The solution was not designed to support more than a single user and was intended to run on a users own PC or private cloud. The final solution will be a subscription based solution that allows multiple users to control and manage their own sandbox environment within a cloud based infrastructure. 

## Security 

Due to the nature of the initial project, there was no direct need to secure the application through anything other than a username/password and white listed IP addresses. While these securities must remain in place, additional measures should be considered, for instance 2FA and session timeouts. A further security document will be drafted to cover these issues in more detailed  as part of the design process. 

## Sandboxing 

As detailed in Single user, each user must have the full ability to access and control their own sandbox and for Tradingview to directly connect to their own environment. 

## Broker Providers

Include the ability to connect to other providers other than just IG.com using an adapter pattern to simplify the scripting and easily allow new adapters to be implemented during the mantenance phase of the product lifecycle. 

## Data Providers

Currently we are just using the Tradingview Webhook API to implement triggered events within our scripts. We should consider FIX over KAFKA as well, and investigate further data providers we might want to consider. perhaps even providing our own service in the further ( i.e. implement charting tools directly into the console using a feed such as [massive.com](http://www.massive.com) or [databento](https://databento.com/)

## Native Cloud

We'll need to host this in a scalable cloud environment, and we'll use Azure. Azure offers an enterprise level performance and deployment infrastructure. On a personal note from myself, Hvaing used both Google Cloud and AWS in the past, This gives me the oppotunity to extend my own skillset. That begin said I will use Terraform initially for deployment to ensure I can deploy on any other hyperscaler agnostically.  

## Deployment

Terraform and Github in the first instance, with a view to include direct deployment via Azure Devops for experience. 

## Front end
We want to provide both a browser and native web app experience, But maintain the webapp to provide a more realistic featureset that one we'd run on a PC / laptop. Need to consider dashboard, easy access to our matrix buttons ( one use case for the application is simply as a "trading controller" for a scalper where a simple full screen tablet view of the Matrix gives the user fast access to placing, closing and managing traders via single button clicks. )

## Tech Stack

While the application is fully intended for the market place once completed, I personally want to use the solution as an oppotunity to brush up on certain coding and infrastucture skills to this end: 

### Back end
Pervious use of NodeJS and 
C# core in the first instance with a view to port to Java / Go and potentially Rust. I'd also like to consider C++. 

Honestly my own personal preference here is a c++ or Go backend - I feel C# and Java are not the best pick  in terms of a high performance backend, but these are the most popular languages currently ( along with Python) so it makes sense to implement in these in terms of demonstrating experience in the languages. 

Of course deployment and scaling will help reduce some of the latancy, but given the scripting engine was previously written in TS, we should consider NodeJS or ClearScript, also perhaps provide the ability for C# scripting.

**IMPORTANT**  
**Sandboxing of these scripts is vital!** for obvious security reasons the scripts must allow no access to the file system or any system resources and execute only in their users own space. The application will be marketed to retail traders initially, so having seperate tenants / container instances will not be considered in the first instance, so its extremely important no access to anything other than the trading subset of APIs and any other generic API's that might be of use.


We'll deploy to a container based architecture which we'll execute locally in Docker but use Azures Container App approach for UAT and production environements.

We'll also use a Document - No SQL database. CosmoDB is the Azure native solution - however once again, we'll used the Adapter pattern to ensure we can swap this out for MongoDB or another scalers repo. 



### Front end

We'll stick with React / Typescript for now. Most popular and probably most robust. We're looking for a full responsive design however we'll be developing a full native mobile environement using React:Native. Consideration around the use  - We can use React Native for mobile front end but with consideration for Dart / Flutter in terms of training and prototyping something new for the learning experience. 

## Scripting

TS initially see Back end above. Scripting documentation and API features will be detailed in a seperate document. 



