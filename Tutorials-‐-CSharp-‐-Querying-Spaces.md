Space Querying is done using the `SpaceSystem` singleton.

The code snippet below, shows how to retrieve the singleton instance for `SpaceSystem`.
```
using Csp;
using Csp.Services;
using Csp.Systems;

var spaceSystem = Csp.Systems.SystemsManager.Get().GetSpaceSystem();
```

You can then proceed to log in using an account or as a guest user, as described in the previous tutorial, entitled “Authenticating”.




### Retrieving all spaces associated with the currently logged in user
```
using CspSystems.SpacesResult spaceResult = await spaceSystem.GetSpaces();

if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.Success)
{
    using var spaces = spaceResult.GetSpaces();
    await EnterSpace(spaces[0]);
}
else if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.InProgress)
{
    Console.WriteLine(“Progress: ” + result.GetRequestProgress());
}
else
{
    // Example failure logging
    Debug.LogError($"Failed to get space". Unable to enter.");
    Debug.LogError($"ToString(result.GetFailureReason())");
}
```

### Retrieving a single space, associated with a particular space id
```
using Csp.Systems.SpaceResult spaceResult = await spaceSystem.GetSpace(“ah34hgt25prv”);


if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.Success)
{
    using var space = spaceResult.GetSpace();
    await EnterSpaceAsync(space);
}
else if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.InProgress)
{
    Console.WriteLine(“Progress: ” + result.GetRequestProgress());
}
else
{
    // Example failure logging
    Debug.LogError($"Failed to get space". Unable to enter.");
    Debug.LogError($"ToString(result.GetFailureReason())");
}
```
Where the id is an alphanumeric string.


### Retrieving spaces associated with a particular user id
```
using CspSystems.SpaceResult spaceResult = await spaceSystem.GetSpacesForUserId(“bc649hnt21h”);

if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.Success)
{
    using var spaces = spaceResult.GetSpaces();
    await EnterSpace(spaces[0]);
}
else if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.InProgress)
{
    Console.WriteLine(“Progress: ” + result.GetRequestProgress());
}
else
{
    // Example failure logging
    Debug.LogError($"Failed to get space". Unable to enter.");
    Debug.LogError($"ToString(result.GetFailureReason())");
}
```
Where the user id is an alphanumeric string. 
It should be noted that this can only be performed by users with elevated privileges. Calling this function without elevated privileges will fail.


### Retrieving spaces by specifying a number of space identifiers associated with the currently logged in user
```
using idArray = new Csp.Common.Array<string>(3);
idArray[0] = “ah34hgt25prv”;
idArray[1] = “ev936bym27c”; 
idArray[2] = “jt94nrp74k”;

using CspSystems.SpacesResult spaceResult = await spaceSystem.GetSpacesByIds(idArray);

if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.Success)
{
    using var spaces = spaceResult.GetSpaces();
    await EnterSpace(spaces[0]);
}
else if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.InProgress)
{
    Console.WriteLine(“Progress: ” + result.GetRequestProgress());
}
else
{
    // Example failure logging
    Debug.LogError($"Failed to get space". Unable to enter.");
    Debug.LogError($"ToString(result.GetFailureReason())");
}
```
Where the space ids are alphanumeric strings.


### Retrieving spaces with the given set of attributes available to the logged in user
```
using CspSystems.SpacesResult spaceResult = await spaceSystem.GetSpacesByAttributes(
    true, 		// isDiscoverable
    false,    	        // isArchivable
    true, 		// requiresInvite
    0, 		        // results skip (in this case start the first result)
    4 		        // results max ( in this case stop at 4)
);
```
Each of the attribute arguments are optional. 
* `isDiscoverable` is set to true if we are searching for spaces which are publicly listed.
* `isArchived` is set to true if we are searching for archived spaces.
* `requiresInvite` is set to true if we are searching for spaces which require an invite to enter.
* The next two arguments are to enable paginating results.
* results skip sets which result to start at (in the above example, the first result)
* results max sets which result to stop the current search (in the above example, result 4)

In the case of the C# wrapper, you can disable pagination, by changing the last two arguments to null values:
```
using CspSystems.SpacesResult spaceResult = await spaceSystem.GetSpacesByAttributes(
    true, 		// isDiscoverable
    false, 	        // isArchivable
    true, 		// requiresInvite
    null,
    null 		// Two null arguments mean all spaces will be retrieved
);

if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.Success)
{
    using var spaces = spaceResult.GetSpaces();
    await EnterSpace(spaces[0]);
}
else if (spaceResult.GetResultCode() == Csp.Systems.EResultCode.InProgress)
{
    Console.WriteLine(“Progress: ” + result.GetRequestProgress());
}
else
{
    // Example failure logging
    Debug.LogError($"Failed to get space". Unable to enter.");
    Debug.LogError($"ToString(result.GetFailureReason())");
}
```