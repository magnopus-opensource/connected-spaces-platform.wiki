Space Querying is done using the SpaceSystem singleton.

The code snippet below, shows how to retrieve the singleton instance for SpaceSystem.
```
#include "CSP/Systems/SystemsManager.h"
#include “CSP/Systems/Spaces/SpaceSystem.h


csp::systems::SystemsManager& systemManager = csp::systems::SystemsManager::Get();
csp::systems::SpaceSystem* spaceSystem = SystemsManager.GetSpaceSystem();
```

You can then proceed to log in using an account or as a guest user, as described in the previous tutorial, entitled “Authentication”.


### Retrieving all spaces associated with the currently logged in user

First, a callback is defined to handle the result of the query call.
```
auto resultHandler = [](const SpacesResult& result)
{
    // Example code responding to a successful query
    if(result.GetResultCode() == csp::systems::EResultCode::Success)
    {
        std::cout<<”SUCCESS: ”<<std::endl;

        for (int i = 0; i < result.GetSpaces().Size(); i++)
        {
            std::cout<<”Space found: ”<<result.GetSpaces()[i].Id<<std::endl;
        } 
        return true;
    }
    else if(result.GetResultCode() == csp::systems::EResultCode::InProgress)
    {
        // Example progress reporting code
        std::cout<<”Progress: ”<<result.GetRequestProgress()<<std::endl;
        return true;
    }
    else
    {
        // Example failure logging
        std::cout<<”Error:<< ToString(result.GetFailureReason())<<std::endl;
        return false;
    }
};
spaceSystem->GetSpaces(resultHandler);
```

Where the space ids are alphanumeric strings.



### Retrieving a single space, associated with a particular space id
```
auto resultHandler = [](const SpaceResult& result)
{
    if(result.GetResultCode() == csp::systems::EResultCode::Success)
    {
        std::cout<<”SUCCESS: ”<<std::endl;

        // Example code responding to a successful query
        std::cout<<”Space found: ”<<result.GetSpace().Id<<std::endl;

        return true;
    }
    else if(result.GetResultCode() == csp::systems::EResultCode::InProgress)
    {
        // Example progress reporting code
        std::cout<<”Progress: ”<<result.GetRequestProgress()<<std::endl;
        return true;
    }
    else
    {
        // Example failure logging
        std::cout<<”Error:<< ToString(result.GetFailureReason())<<std::endl;
        return false;
    }
};

SpaceSystem->GetSpace(“ah34hgt25prv”, resultHandler);
```

Where the space id is an alphanumeric string.


### Retrieving all spaces associated with a particular user id
```
auto resultHandler = [](const SpacesResult& result)
{
    // Example code responding to a successful query
    if(result.GetResultCode() == csp::systems::EResultCode::Success)
    {
        std::cout<<”SUCCESS: ”<<std::endl;

        for (int i = 0; i < result.GetSpaces().Size(); i++)
        {
	    std::cout<<”Space found: ”<<result.GetSpaces()[i].Id<<std::endl;
        } 

        return true;
    }
    else if(result.GetResultCode() == csp::systems::EResultCode::InProgress)
    {
        // Example progress reporting code
	std::cout<<”Progress: ”<<result.GetRequestProgress()<<std::endl;
	return true;
    }
    else
    {
	// Example failure logging
        std::cout<<”Error:<< ToString(result.GetFailureReason())<<std::endl;
        return false;
    }
};

SpaceSystem->GetSpacesForUserId(
    “bc649hnt21h”, 
    resultHandler
);
```
Where the user id is an alphanumeric string. 
It should be noted that this can only be performed by users with elevated privileges. Calling this function without elevated privileges will fail.

### Retrieving spaces by specifying a number of space identifiers associated with the currently logged in user

```
auto resultHandler = [](const SpacesResult& result)
{
    // Example code responding to a successful query
    if(result.GetResultCode() == csp::systems::EResultCode::Success)
    {
        std::cout<<”SUCCESS: ”<<std::endl;

        for (int i = 0; i < result.GetSpaces().Size(); i++)
        {
            std::cout<<”Space found: ”<<result.GetSpaces()[i].Id<<std::endl;
        } 
        return true;
    }
    else if(result.GetResultCode() == csp::systems::EResultCode::InProgress)
    {
        // Example progress reporting code
        std::cout<<”Progress: ”<<result.GetRequestProgress()<<std::endl;
        return true;
    }
    else
    {
        // Example failure logging
        std::cout<<”Error:<< ToString(result.GetFailureReason())<<std::endl;
        return false;
    }
};

spaceSystem->GetSpacesByAttributes(
    true, 	// isDiscoverable
    false, 	// isArchived
    true, 	// requiresInvite
    0, 		// results skip (in this case start the first result)
    4, 		// results max ( in this case stop at 4)
    resultHandler	
);


```

Each of the attribute arguments are optional.
* `isDiscoverable` is set to true if we are searching for spaces which are publicly listed.
* `isArchived` is set to true if we are searching for archived spaces.
* `requiresInvite` is set to true if we are searching for spaces which require an invite to enter.
* The next two arguments are to enable paginating results.
* `resultsSkip` sets which result to start at (in the above case, the first result)
* `resultsMax` sets which result to stop the current search (in the above example, result 4)

You could then fetch the next 5 spaces in the following way:
```
spaceSystem->GetSpacesByAttributes(
    true,    // isDiscoverable
    false,   // isArchivable
    true,    // requiresInvite
    5, 	     // results skip (in this case start at space result 5)
    9, 	     // results max ( in this case stop at 9)
    resultHandler
);
```

You can disable pagination, by changing the last two arguments to zero values:

```
spaceSystem->GetSpacesByAttributes(
    true,    // isDiscoverable
    false,   // isArchivable
    true,    // requiresInvite
    0, 	     // resultsSkip
    0, 	     // resultsMax
    resultHandler
);
```