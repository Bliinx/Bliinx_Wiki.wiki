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
  </tr>
  <tr>
    <td><b>firstname</b></td>
    <td>string</td>
    <td>64 characters</td>
    <td>The firstname of said contact</td>
  </tr>
  <tr>
    <td><b>lastname</b></td>
    <td>string</td>
    <td>64 characters</td>
    <td>The lastname of said contact</td>
  </tr>
  <tr>
    <td><b>timestamp_creation</b></td>
    <td>number</td>
    <td></td>
    <td>Amount of miliseconds since 1970 until the last edition of said contact</td>
  </tr>
  <tr>
    <td><b>timestamp_edition</b></td>
    <td>number</td>
    <td></td>
    <td>Amount of miliseconds since 1970 until the creation of said contact</td>
  </tr>
</table>