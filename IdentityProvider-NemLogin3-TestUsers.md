## Creating test users for NemLog-in
NemLog-in supports authentication with both NemID and MitID. 

To create a NemID or MitID test user, visit Digitaliseringsstyrelsen's page https://tu.nemlog-in.dk/testportal/. There you will find documentation for creating the different kinds of identities.

## Testing Citizen Delegation Privileges
We have requested a test user with citizen delegation privileges from Digitaliseringsstyrelsen.

* Username: Charlotte3463
* Password: asasas12

To test a user with citizen delegation privileges using test.identity.kmd.dk:
1. Go to https://test.identity.kmd.dk, choose an app and select the NemLogin-3-Test-Public claims provider.
2. Go to the "Test login" tab and enter the username and password above. 
3. The privilege should appear as a https://data.gov.dk/model/core/eid/privilegesIntermediate claim when logged in.

## Testing user with a Professional Profile ("erhvervsbruger")
We have created a test user that also has a professional profile when logging into either NemLogin-3-Test-Public or NemLogin-3-Test-Private.

* Username: Burcin11971
* Password: asasas12

To test a user with a professional profile using test.identity.kmd.dk:
1. Go to https://test.identity.kmd.dk, choose an app and select the NemLogin-3-Test-Public or NemLogin-3-Test-Private claims provider.
2. Go to the "Test login" tab and enter the username and password above. 
3. You should be presented with the option to login using either the test user's Natural Profile ("Log på som privatperson") or their Professional Profile ("Log på som erhvervsbruger"). Select the second option to receive claims related to their professional profile.