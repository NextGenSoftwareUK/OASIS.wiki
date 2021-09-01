# Project architecture
This project is built on the principle of multilayer architecture. Where the first Presentation layer is the API project - _NextGenSoftware.OASIS.API.ONODE.WebAPI_ ([http://api.oasisplatform.world/](http://api.oasisplatform.world/)). All other projects in the solution are providers, template or tests.

# Project description
A providers is projects in which various technologies and APIs are integrated, each of them is a library project (modules) that connects (links) with the NextGenSoftware.OASIS.API.ONODE.WebAPI project (main Presentation layer). Each of the providers (projects) has a class that implements the **IOASISStorage**, **IOASISNET** interfaces and which inherits from the abstract class **OASISStorageBase**. NextGenSoftware.OASIS.API.ONODE.WebAPI project then chooses which provider to use. The ProviderManager class is responsible for this. The provider manager is wrapped in an oasis loader and it looks at the OASIS DNA JSON file to determine which providers to use and when, etc.

# Collaboration a project
Before getting started, please read this [Gitflow](https://www.atlassian.com/en/git/tutorials/comparing-workflows/gitflow-workflow) tutorial. In short, for each task, create a new branch, and upon completion of the work, create Pull Requests.