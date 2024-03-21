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

   Here we used **Static Path** column value as `users/1`, which returns only the user whose id is 1.

3. Click on **Execute** action to run the selected API Function, the results are generated and available on the API Message. Click **Yes** to open the 
   API Message.
   ![image](https://github.com/SuiteEngine/APIEngine/wiki/HowToDocs/HowTo-APIMappings/HowTo-APIMappings-Assets/API_Mapping_API_Function_Execute.png)

4. In the API Message window you can see, how the **Query Request** was formed and how the **Response** looks like in a json format.
   ![image](https://github.com/SuiteEngine/APIEngine/wiki/HowToDocs/HowTo-APIMappings/HowTo-APIMappings-Assets/API_Mapping_API_Message.png)

5. Now we have the response data, if we want to create this response data as a table records, we need to define API Mappings for this.