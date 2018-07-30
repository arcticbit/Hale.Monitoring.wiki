## Simplify encryption / communication
- Use regular HTTPS for Agent->Server communication.
- **Optional**: Add ACME-client to renew certificates automatically
- When agent starts; establish encryption keys (through HTTPS session) with server  

This way no keys has to be shipped with the .msi and the only customization needed is the server URL.  

#### Progress:
 - [ ] Replace Agent->Server API
 - [ ] Add default testing cert for server (and perhaps generation?)
 - [ ] Add new encryption key transfer for Server
 - [ ] Add new encryption key transfer for Agent
 - [ ] Add ACME-client for certificate renewal

***

## Use new frameworks
- Agent / Server: NETCOREAPP2.1 / NET471 (WIN / MONO 5.12+)
- Libraries: NETSTANDARD2
#### Progress:
 - [x] Convert projects to new SDK csproj format
 - [x] Move to dual framework targeting
 - [x] Migrate to Entity Framework Core
 - [x] Migrate to Asp.NET Core
 - [ ] Fix module runtime on .NET Core
 - [ ] Fix OS-related issues