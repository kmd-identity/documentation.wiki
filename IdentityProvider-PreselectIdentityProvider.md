## Pre-select Identity Provider

It is possible to skip the default Identity Provider selection page by specifying domain_hint as a parameter in the query string.

Have a look at the [KMD Identity sample and test applications](Sample-and-test-applications). They use domain_hint.

### The list of Identity Providers and their corresponding domain_hint:

| Identity Provider                                         | domain_hint                                     |
| --------------------------------------------------------- | ----------------------------------------------- |
| KMD AD                                                    | kmd-ad-prod                                     |
| Context Handler - Test Integration                        | ContextHandler-Test-KMDIdentityFederationTester |
| NemLog-in 3 - DevTest - Private Service Providers         | NemLogin-DevTest-Private-KMD                    |
| NemLog-in 3 - DevTest - Public Service Providers          | NemLogin-DevTest-Public-KMD                     |
| NemLog-in 3 - IntegrationTest - Private Service Providers | NemLogin-3-Test-Private                         |
| NemLog-in 3 - IntegrationTest - Public Service Providers  | NemLogin-3-Test-Public                          |