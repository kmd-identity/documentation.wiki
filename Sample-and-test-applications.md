KMD Identity sample and test applications can be found in our public [github repository](https://github.com/kmd-identity/testapplications).
- Ensure you have [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) Installed
- Clone the [testapplications repository](https://github.com/kmd-identity/testapplications) or pull the latest changes
- Open the solution and set one of the websites as startup project
  - The OpenID website can call the API in the solution after a user has authenticated. Make sure you have the OpenID website and API set up as [multiple startup projects](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-set-multiple-startup-projects)
- Run the website

A deployed version of the test application websites can be accessed here: https://test.identity.kmd.dk/