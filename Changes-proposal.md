### Simplify encryption / communication
- Use regular HTTPS for Agent->Server communication.
- **Optional**: Add ACME-client to renew certificates automatically
- When agent starts; establish encryption keys (through HTTPS session) with server  

This way no keys has to be shipped with the .msi and the only customization needed is the server URL.  

### Use new frameworks
- Agent / Server: NETCOREAPP2.1
- Libraries: NETSTANDARD2