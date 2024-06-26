Space Querying is done using the `SpaceSystem `singleton.

The code snippet below, shows how to retrieve the singleton instance for `SpaceSystem`.

`const spaceSystem = systemsManager.getSpaceSystem();`

You can then proceed to log in using an account or as a guest user, as described in the previous tutorial, entitled “Authenticating”.


### Retrieving all spaces associated with the currently logged in user
```
const spacesResult = await spaceSystem.getSpaces();

if (spaceResult.getResultCode() === Systems.EResultCode.Success)
{
    let spaces = spacesResult.GetSpaces();
    // Enter space
    const enterSpaceResult = await spaceSystem.enterSpace(spaces[0].id, false);
    console.log("Enter Space", resultStatus(enterSpaceResult));
    enterSpaceResult.delete();
    spaces.delete();
}
else if (spaceResult.getResultCode() === Systems.EResultCode.InProgress)
{
    console.log(“In progress: “, result.GetRequestProgress());
    enterSpaceResult.delete();
}
else
{
    console.log("Failed to get spaces", resultStatus(spacesResult));
    enterSpaceResult.delete();
}
```


### Retrieving a single space, associated with a particular id
```
let spaceId = “ah34hgt25prv”;

const spaceResult = await spaceSystem.getSpace(spaceId);

if (spaceResult.getResultCode() === Systems.EResultCode.Success)
{
    let space = spacesResult.GetSpace();
    // Enter space
    const enterSpaceResult = await spaceSystem.enterSpace(space.id, false);
    console.log("Enter Space", resultStatus(enterSpaceResult));
    enterSpaceResult.delete();
    spaces.delete();
}
else if (spaceResult.getResultCode() === Systems.EResultCode.InProgress)
{
    console.log(“In progress: “, result.GetRequestProgress());
    enterSpaceResult.delete();
}
else
{
    console.log("Failed to get spaces", resultStatus(spacesResult));
    enterSpaceResult.delete();
}
```


### Retrieving spaces associated with a particular user id
```
let user_id = “bc649hnt21h”;

const spacesResult = await spaceSystem.getSpacesForUserId(user_id);

if (spaceResult.getResultCode() === Systems.EResultCode.Success)
{
    let spaces = spacesResult.GetSpaces();
    // Enter space
    const enterSpaceResult = await spaceSystem.enterSpace(spaces[0].id, false);
    console.log("Enter Space", resultStatus(enterSpaceResult));
    enterSpaceResult.delete();
    spaces.delete();
}
else if (spaceResult.getResultCode() === Systems.EResultCode.InProgress)
{
    console.log(“In progress: “, result.GetRequestProgress());
    enterSpaceResult.delete();
}
else
{
    console.log("Failed to get spaces", resultStatus(spacesResult));
    enterSpaceResult.delete();
}
```
It should be noted that this can only be performed by users with elevated privileges. Calling this function without elevated privileges will fail.


### Retrieving spaces, by specifying a number of space identifiers associated with the currently logged in user
```
let space_ids = [ “ah34hgt25prv”, 
“ev936bym27c”, 
“jt94nrp74k” ];

const spacesResult = await spaceSystem.getSpacesByIds(space_ids);

if (spaceResult.getResultCode() === Systems.EResultCode.Success)
{
    let spaces = spacesResult.GetSpaces();
    // Enter space
    const enterSpaceResult = await spaceSystem.enterSpace(spaces[0].id, false);
    console.log("Enter Space", resultStatus(enterSpaceResult));
    enterSpaceResult.delete();
    spaces.delete();
}
else if (spaceResult.getResultCode() === Systems.EResultCode.InProgress)
{
    console.log(“In progress: “, result.GetRequestProgress());
    enterSpaceResult.delete();
}
else
{
    console.log("Failed to get spaces", resultStatus(spacesResult));
    enterSpaceResult.delete();
}
```

### Retrieving spaces with the given set of attributes available to the logged in user
```
const spacesResult = await spaceSystem.getSpacesByAttributes(
    true, 		// isDiscoverable
    false, 	        // isArchivable
    true, 		// requiresInvite
    0, 		        // results skip (in this case start the first result)
    4 		        // results max ( in this case stop at 4)
);

if (spaceResult.getResultCode() === Systems.EResultCode.Success)
{
    let spaces = spacesResult.GetSpaces();
    // Enter space
    const enterSpaceResult = await spaceSystem.enterSpace(spaces[0].id, false);
    console.log("Enter Space", resultStatus(enterSpaceResult));
    enterSpaceResult.delete();
    spaces.delete();
}
else if (spaceResult.getResultCode() === Systems.EResultCode.InProgress)
{
    console.log(“In progress: “, result.GetRequestProgress());
    enterSpaceResult.delete();
}
else
{
    console.log("Failed to get spaces", resultStatus(spacesResult));
    enterSpaceResult.delete();
}
```

Each of the attribute arguments are optional. 
* `isDiscoverable `is set to true if we are searching for spaces which are publicly listed.
* `isArchived `is set to true if we are searching for archived spaces.
* `requiresInvite `is set to true if we are searching for spaces which require an invite to enter.
* The next two arguments are to enable paginating results.
* `resultsSkip `sets which result to start at (in the above case, the first result)
* `resultsMax `sets which result to stop the current search (in the above example, result 4)

You can disable pagination, by changing the last two arguments to null values:
```
const spacesResult = await spaceSystem.getSpacesByAttributes(
    true, 		// isDiscoverable
    false, 	        // isArchivable
    true, 		// requiresInvite
    null, 		
    null 		// Two null arguments mean all spaces will be retrieved
);

if (spaceResult.getResultCode() === Systems.EResultCode.Success)
{
    let spaces = spacesResult.GetSpaces();
    // Enter space
    const enterSpaceResult = await spaceSystem.enterSpace(spaces[0].id, false);
    console.log("Enter Space", resultStatus(enterSpaceResult));
    enterSpaceResult.delete();
    spaces.delete();
}
else if (spaceResult.getResultCode() === Systems.EResultCode.InProgress)
{
    console.log(“In progress: “, result.GetRequestProgress());
    enterSpaceResult.delete();
}
else
{
    console.log("Failed to get spaces", resultStatus(spacesResult));
    enterSpaceResult.delete();
}
```