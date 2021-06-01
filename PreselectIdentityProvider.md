### Pre-select Identity Provider

It is possible to skip the default Identity Provider selection page by specifying domain_hint as a parameter in the query string.

Have a look at the [KMD Identity sample and test applications](SampleAndTestApps). They use domain_hint.


The list of Identity Providers and their corresponding domain_hint:

| Identity Provider                      | domain_hint                                     |
| -------------------------------------- |:-----------------------------------------------:|
| Context Handler - Test Integration     | ContextHandler-Test-KMDIdentityFederationTester |
| NemLog-in3 - Private Service Providers | NemLogin-DevTest-Private-KMD                    |
| NemLog-in3 - Public Service Providers  | NemLogin-DevTest-Public-KMD                     |