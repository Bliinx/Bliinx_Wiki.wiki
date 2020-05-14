<p align="center">
  <img width="250" height="250" src="https://img.icons8.com/clouds/300/000000/cloud-database.png"><br>
Here is all the data structure of our database, with explanations on how and where we got the information in the first place. For every field, there is also a justification for why we store it.
</p>

## Contact Object
### Description
The contact object refers to anyone that your organization had an interaction with. This means that if anyone in your organization used their business email and interacted either by email or in a meeting with an individual, this or these individuals will be stored in our database.

### Where was it acquired
Using the Outlook API, we acquired all emails and events that the members of your organizations were a part of, and we then synchronize every email address (and name if it was available at the time) that were a part of those interactions.

### Data structure
<table>
  <tr>
    <th>Field name</th>
    <th>Type</th>
    <th>Limitation</th>
    <th>Description</th>
    <th>Is required</th>
  </tr>
  <tr>
    <td><code>id</code></td>
    <td>string</td>
    <td>8-4-4-4-12</td>
    <td>The global unique identifier for the contact</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>ownerId</code></td>
    <td>string</td>
    <td>8-4-4-4-12</td>
    <td>The global unique identifier of the user that created said contact</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>firstname</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The firstname of said contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>lastname</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The lastname of said contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The domain to which organization this contact belongs to</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>emailAddress_business</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The business email of said contact</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>emailAddress_personnal</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The personnal email of said contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>timestamp_creation</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of miliseconds since 1970 until the last edition of said contact</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>timestamp_edition</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of miliseconds since 1970 until the creation of said contact</td>
    <td>Yes</td>
  </tr>
</table>

### Exemple
<pre>
{
  "id": "123e4567-e89b-12d3-a456-426652340000",
  "ownerId": "234e4567-e89b-12d3-a456-426652340000",
  "domain": "bliinx.com",
  "firstname": "Jean",
  "lastname": "Attoyan",
  "position": "CEO",
  "company": "Some Client Company",
  "emailAddress_business": "jean.attoyan@someclientcompany.com",
  "emailAddress_personnal": "jean.attoyan@someclientcompany.com",
  "phone_business": "(555) 555-5555",
  "phone_mobile": "(555) 555-5555",
  "extension_business": "1234",
  "address_number": "123",
  "address_street": "Saint-Laurent",
  "address_city": "Montréal",
  "address_state": "Québec",
  "address_country": "Canada",
  "timestamp_creation": 800596800000,
  "timestamp_edition": 800596800000,
}
</pre>
