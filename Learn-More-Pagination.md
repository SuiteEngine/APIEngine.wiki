# How to Fetch Paginated Data in API Engine

## Overview

Some external APIs return data in paginated responses, meaning that only a subset of records is included in each response, with additional data available via a "next link" provided by the API. The SuiteEngine API Engine has built-in support for handling pagination, allowing API requests to automatically retrieve subsequent pages of data.

The API Engine will automatically execute the Next Function Code (as defined in the API Function record) when the Next Link field on the API Message is populated. The value stored in this field will be transferred to the Link field of the next API Message, which can then be used to construct the next request.  This data can either:
- Overwrite the endpoint URL entirely
- Be used as a parameter in the next API request

There are two approaches to fetching paginated data:

### Option 1: Using Mappings
If the next link data is included in the response body, it can be extracted and mapped directly to the Next Link field in the API Message. This is the simplest approach, as it does not require any additional development effort.

### Steps:
Open the API Set record.
Navigate to the API Mapping for the relevant API Call.
Locate the field in the response body that contains the pagination link.
Map this field to the Next Link field on the API Message.
Note: This option may not always work, as some APIs structure pagination differently. If mapping alone does not correctly populate the Next Link field, use Option 2.


### Option 2: Implementing the "Get Next Link" Interface
If direct mapping is not sufficient, you can implement the GetNextToken interface to dynamically extract the next link from the API response. This requires extending the "SENAPIRespNxtTokenProcessing" enumeration and providing custom logic.

### Steps:
Extend the "SENAPIRespNxtTokenProcessing" enumeration.
Implement the GetNextToken procedure.
This procedure receives the API Message and the API Response Message as parameters.
It should extract the next link from the response and return it as a string.
Assign your new enumeration value to the Next Link Processing Method in the API Function record.