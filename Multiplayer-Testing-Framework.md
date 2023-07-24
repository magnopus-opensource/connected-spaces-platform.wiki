The Multiplayer testing framework is a C# framework for testing multiple instances of CSP running as separate users in a space.

Since CSP does not currently support multiple instances in one process it is necessary to wrap each instance in a separate process, running one process for each user being tested.

> Note the work for this involves refactoring FDN to not use POCO which contains statics that prevent multiple FND instances from working correctly.

To achieve this, CSP is wrapped by the multiplayer testing framework in a simple C# process which can be found in [\Tests\Multiplayer](https://github.com/magnopus-opensource/connected-spaces-platform/tree/develop/Tests/Multiplayer). This creates a C# command line application that takes a number of parameters used for inter-process communication.

```c#
// NamedPipe name used by ServiceWire for inter process comms
var pipeName = args[0];
// Working directory to store log files
var sessionDirectory = args[1];
// Unique session name based on start time and date of test run
var sessionName = args[2];
// 100ns resolution start time from system timer
// used to synchronise timestamps across processes
long sessionStart = long.Parse(args[3]);
```

Instances of this process can be created by calling `CreateMultiplayerTestClient` in [TestHelper.cs](https://github.com/magnopus-opensource/connected-spaces-platform/blob/develop/Tests/CSharp/src/TestHelper.cs).

The testing framework uses [ServiceWire](https://github.com/tylerjensen/ServiceWire) for interprocess communication, implementing a `IMultiplayerTestClient` interface with ServiceWire handling the RPC calls to this interface over a [NamedPipe](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes).

This is then used by the ClientElectionTest in [MultiprocessTest.cs](https://github.com/magnopus-opensource/connected-spaces-platform/blob/develop/Tests/CSharp/src/Tests/MultiprocessTests.cs) to create a configurable number of user instances for testing.

# Logging and Debugging

A key factor in the usefulness of the testing framework is that a developer can use the tests to test and debug the functionality of the multiplayer system when many clients are sending and processing concurrent asynchronous messages.

To help make sense of events that may happen concurrently across clients, and avoid them getting garbled and interleaved, the latest version uses a concurrent queue of event objects that are keyed by a 100ns system clock so that event times are unique.

This allows the fine-grain ordering of events across different processes to be determined in the log output which is done by a background thread writing to a file. Each process writes it’s events to a separate file and then they are all merged into one at the end of the test.

![image](https://github.com/magnopus-opensource/connected-spaces-platform/assets/99482500/33472a1d-72b3-4ca6-8c49-cbb71c975b3f)

```
[000355597400|TestClient6|10:33:50.4126552] OnElectionComplete: Elected Leader is 606
[000355597643|TestClient4|10:33:50.4126552] ClientElectionManager::SetLeader ClientId=606
[000355598504|TestClient6|10:33:50.4126552] ClientElectionManager::SetLeader ClientId=606
[000355606458|TestClient8|10:33:50.4136565] ClientElectionManager::OnClientElectionEvent called. Event=0, Id=602
[000355607776|TestClient8|10:33:50.4136565] ClientProxy::HandleElectionEvent ClientId=602
[000355609191|TestClient8|10:33:50.4136565] SendNetworkEventToClient Target=602 Source=606 Type=1
[000355969317|TestClient2|10:33:50.4499303] ClientElectionManager::Update - Leader is 606
[000355969683|TestClient2|10:33:50.4499303] Tick Frame 53 - Leader is 606
[000355972151|TestClient3|10:33:50.4499303] ClientElectionManager::Update - Leader is 606
[000355972568|TestClient3|10:33:50.4499303] Tick Frame 53 - Leader is 606
[000355974622|TestClient4|10:33:50.4499303] ClientElectionManager::Update - Leader is 606
[000355974987|TestClient4|10:33:50.4509289] Tick Frame 53 - Leader is 606
[000355977088|TestClient5|10:33:50.4509289] ClientElectionManager::Update - Leader is 606
[000355977396|TestClient5|10:33:50.4509289] Tick Frame 53 - Leader is 606
[000355979670|TestClient6|10:33:50.4509289] ClientElectionManager::Update - Leader is 606
[000355981551|TestClient6|10:33:50.4509289] Tick Frame 53 - Leader is 606
[000355983402|TestClient7|10:33:50.4509289] Tick Frame 53 - Leader is 0
[000355987366|TestClient8|10:33:50.4519297] TestScript onTick called 
[000355988231|TestClient8|10:33:50.4519297] Tick Frame 53 - Leader is 606
[000356232289|TestClient2|10:33:50.4759475] ClientElectionManager::OnClientElectionEvent called. Event=1, Id=601
[000356233729|TestClient2|10:33:50.4759475] ClientProxy::HandleElectionResponseEvent ClientId=601 Pending=6
[000356266853|TestClient3|10:33:50.4799297] ClientElectionManager::OnClientElectionEvent called. Event=1, Id=602
[000356268331|TestClient3|10:33:50.4799297] ClientProxy::HandleElectionResponseEvent ClientId=602 Pending=5
[000356317385|TestClient2|10:33:50.4849280] ClientElectionManager::OnClientElectionEvent called. Event=1, Id=602
[000356317743|TestClient3|10:33:50.4849280] ClientElectionManager::OnClientElectionEvent called. Event=1, Id=603
[000356318581|TestClient2|10:33:50.4849280] ClientProxy::HandleElectionResponseEvent ClientId=602 Pending=5
[000356319206|TestClient3|10:33:50.4849280] ClientProxy::HandleElectionResponseEvent ClientId=603 Pending=4
[000356373608|TestClient3|10:33:50.4899588] ClientElectionManager::OnClientElectionEvent called. Event=1, Id=604
[000356374586|TestClient3|10:33:50.4899588] ClientProxy::HandleElectionResponseEvent ClientId=604 Pending=3
[000356409866|TestClient7|10:33:50.4939599] ClientElectionManager::OnClientElectionEvent called. Event=2, Id=606
[000356411509|TestClient7|10:33:50.4939599] ClientProxy::HandleElectionLeaderEvent LeaderId=606
```

# Known Issues
* Note that these tests are designed to be run locally by a developer, not on a build machine.
* You’ll need to create N test accounts to be able to test a Space with N users.
* It is necessary to build the test framework with Visual Studio 2022, otherwise you will see an error/crash from ServiceWire when it tries to create the process.