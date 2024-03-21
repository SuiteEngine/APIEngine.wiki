# How to Create an API Mapping

This section will describe about how to create Api Mappings to an existing Api Function. If you don't know how to create an API Function, please refer [How To Create API Function](https://github.com/SuiteEngine/APIEngine/wiki/How-To-Create-API-Function).

API Mapping is nothing but mapping the results of an API Function response to an existing database table within the Business Central system.

## Simple API Mapping
For easy understanding the API Mapping behavior, here we are trying to describe a Simple API Mapping process. We are trying to use a demo/testing api urls to explain this.

For example, let's assume that your API Function retrieves only single result when it is executed, and you want to create a new record in the database table with that data results (api response data). The below process explains you how to achieve this.

1. Create an [API Set](https://github.com/SuiteEngine/APIEngine/wiki/HowTo-CreateAPISet)
   In this case create an API Set as below.
![image](https://github.com/SuiteEngine/APIEngine/wiki/HowToDocs/HowTo-APIMappings/HowTo-APIMappings-Assets/API_Mapping_API_Set.png)

2. Create an [API Function](https://github.com/SuiteEngine/APIEngine/wiki/How-To-Create-API-Function)
   In this case create an API Function as below.
![image](https://github.com/SuiteEngine/APIEngine/wiki/HowToDocs/HowTo-APIMappings/HowTo-APIMappings-Assets/API_Mapping_API_Function.png)
