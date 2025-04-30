NemLog-In3 does not issue CPR as a claim for private service providers. <br>
If your application needs this claim, the solution is to have a custom claims endpoint, further description is found [here](Custom-Claims). <br>
This endpoint must return a response containing the property: "requirecpr". It can have any value, even an empty one. <br>

Either of these examples will get the CPR: <br>

{<br>
&nbsp;&nbsp;"requirecpr": ""<br>
}<br>

or <br>
{<br>
&nbsp;&nbsp;"requirecpr": "true"<br>
}<br>

or <br>
{<br>
&nbsp;&nbsp;"requirecpr": "random value"<br>
}<br>

## How it works
1) During a login flow KMD Identity will call your registered custom claims endpoint.
2) The endpoint will return a JSON response which includes the "requirecpr" property. 
3) KMD Identity will ask the user for their CPR. <br>
4) The users input will be validated through a NemLog-in service called ​Subject matches CPR. <br>
5) The CPR will be included in the issued token from KMD Identity. <br>

## Important to note
If the custom claims endpoint includes a property named CPR in the JSON, no matter what value it has, KMD Identity will not ask the user for CPR, <br>
but add the value from the endpoint. <br>

Example that will **not** prompt the user for CPR: <br>

{<br>
&nbsp;&nbsp;"requirecpr": "",<br>
&nbsp;&nbsp;"cpr": "any cpr"<br>
}<br>

## How to get started 
If you already have a custom claims endpoint set up with KMD Identity, just include the "requirecpr" property in your JSON response. <br>

Otherwise, you can find the requirements and instructions for setting one up [here](Custom-Claims).  