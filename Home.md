# Welcome to the MessageBoard wiki!

This is a simple code kata to demonstrate building a Message Board REST Api for 3 simple actions
* Get all messages (GET)
* Get a single message (GET)
* Creating a new message (POST)

## Allowances made

As a trade-off for developing this Api quickly, certain considerations were omitted.  
These include:-

**Security**
This Api allows anonymous access which could be dangerous.
There may be sensitive data or you may wish to prevent over-use of the service.

**Versioning**
This Api has one version.  

**Caching**
There is no caching of data here, which could impact performance on scaling up.  

**Paging**
There is no paging of data here, which could impact performance while the user is pulling back all the data!

**Formatting output**
You may wish to consider that different users may wish to receive the data in several formats (e.g. json / xml/)

**Error Handling**
There are several things to consider here.
1. Validating the user input.
2. Idempotency - A user creating the same record twice (on POST)
3. The use of friendly error codes (on certain occasions) as well as status codes to inform the user why there was an error.  

  


