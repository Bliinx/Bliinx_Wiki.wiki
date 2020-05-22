<p align="center">
  <img width="250" height="250" src="https://img.icons8.com/clouds/300/000000/cloud-database.png"><br>
Here is all the data structure of our database, with explanations on how and where we got the information in the first place. For every field, there is also a justification for why we store it.
</p>


## Contact Object
### Description
The contact object refers to anyone that your organization had an interaction with. This means that if anyone in your organization used their business email and interacted either by email or in a meeting with an individual, this or these individuals will be stored in our database.

### Where was it acquired
Using the Outlook API, we acquired all emails and events that the members of your organizations were a part of, and we then synchronize every email address (and name if it was available at the time) that were a part of those interactions. A second possible synchronization is the one from the Outlook contacts API (any contacts created by a user in Outlook). Contacts can also be created by users.

### Why was it acquired
In addition to showing the interactions of the contacts, our goal is also to provide intelligence on a per-contact basis. In order to provide this intelligence, we need as much information as possible on the different sources of interactions.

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
    <td><code>lastEditorId</code></td>
    <td>string</td>
    <td>8-4-4-4-12</td>
    <td>The global unique identifier of the user that last edited said contact</td>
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
    <td><code>phone_business</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The business phone of the contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>phone_personnal</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The mobile phone of the contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>extension_business</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>the extension of the business phone provided</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>address_number</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The number of the address of the contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>address_street</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The street of the address of the contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>address_city</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The city of the address of the contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>address_state</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The state of the address of the contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>address_country</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The country of the address of the contact</td>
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
  "lastEditorId": "567e4567-e89b-12d3-a456-426652340000",
  "domain": "my.organization.com",
  "firstname": "Jean",
  "lastname": "Attoyan",
  "position": "CEO",
  "company": "Some Client Company",
  "emailAddress_business": "jean.attoyan@some.client.company.com",
  "emailAddress_personnal": "jean.attoyan@some.client.company.com",
  "phone_business": "(555) 555-5555",
  "phone_mobile": "(444) 444-4444",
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


## Group Object
### Description
Groups are a representation of a group of contacts, users, or both. There are several different types defined either by the user or by the type of acquisition.

### Where was it acquired
There are two different ways to generate them, either by acquiring the organization's groups and synchronizing them or by user creations. 

### Why was it acquired
Some emails that are sent to a group of contacts are sent to a group, which is by itself an email. We need to retrieve all those emails related to a group email in order to understand which individuals in a network was targeted by a group email. Furthermore, our users have told us several times that seeing interactions between an individual and a group of contacts (whoever it may be in that group) would be extremely valuable.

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
    <td>The global unique identifier of the user that created said group</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>lastEditorId</code></td>
    <td>string</td>
    <td>8-4-4-4-12</td>
    <td>The global unique identifier of the user that last edited said group</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The domain to which organization this contact belongs to</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>displayName</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The name of the group</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>type</code></td>
    <td>string</td>
    <td>64 characters max - either <code>project</code>, <code>list</code>, <code>team</code> or <code>outlook</code></td>
    <td>The type of the group</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>mail</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>An email address associated with the group, if the group was synchronize from Outlook</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>member_contact</code></td>
    <td>string[]</td>
    <td></td>
    <td>A list of contacts' <code>id</code> that refers to the contacts contained</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>member_user</code></td>
    <td>string[]</td>
    <td></td>
    <td>A list of users' <code>id</code> that refers to the users contained</td>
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
  "domain": "your.company.domain.com"
  "ownerId": "234e4567-e89b-12d3-a456-426652340000",
  "lastEditorId": "567e4567-e89b-12d3-a456-426652340000",
  "domain": "my.organization.com",
  "displayName": "Super Group",
  "type": "project",
  "mail": "super.group@my.organization.com",
  "member_contact": [
    "123e4567-e89b-12d3-a456-426652340000",
    "456e4567-e89b-12d3-a456-426652340000",
    "789e4567-e89b-12d3-a456-426652340000"
  ],
  "member_user": [
    "123e1234-e89b-12d3-a456-426652340000",
    "456e5678-e89b-12d3-a456-426652340000",
    "789e9012-e89b-12d3-a456-426652340000"
  ],
  "timestamp_creation": 800596800000,
  "timestamp_edition": 800596800000,
}
</pre>


## Calendar Object
### Description
This data is used to track the different times of synchronization (earliest and latest item sync) to ensure that we always have all the required event data of our users.

### Where was it acquired
Builtin Bliinx via our own synchronization method, and using the calendars names/id given by the user's environment.

### Why was it acquired
We get it to synchronize any new events, or past events if the company decides to increase the time frame in which it whiches to have their interactions.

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
    <td>The global unique identifier for the calendar in Bliinx</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 char</td>
    <td>The domain to which the mailbox belongs</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>outlookId</code></td>
    <td>string</td>
    <td>Outlook Id</td>
    <td>The global unique identifier for the calendar in Outlook</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>isSyncRequired</code></td>
    <td>boolean</td>
    <td></td>
    <td>Tracked variable for scheduled synchronization</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>calendarNextPageURL</code></td>
    <td>string</td>
    <td>URL format</td>
    <td>The URL of the next calendar items we're trying to obtain</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>earliestEventSync</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of milliseconds since 1970 until the first event sync in the calendar</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>latestEventSync</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of milliseconds since 1970 until the last event sync in the targeted mailbox</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>usersSubscribed</code></td>
    <td>string[]</td>
    <td>Size or array > 0</td>
    <td><code>id</code> of users that have access to said calendar for the synchronization.</td>
    <td>Yes</td>
  </tr>
</table>

### Exemple
<pre>
{
  "id": "123e4567-e89b-12d3-a456-426652340000",
  "domain": "your.company.domain.com"
  "outlookId": "AAMkAGYzMjUxMDVhLWZiN2UtNDFhZS1hNGIzLTgxNWM1NWRhOTg5ZQBGAAAAAAAb8huMcDF0TLbNxRV5gbzsBwDfcktLeq_1SrToW8CxgT52AAAAAAEGAADfcktLeq_1SrToW8CxgT52AAAAABHkAAA=",
  "isSyncRequired": false,
  "calendarNextPageURL": "https://graph.microsoft.com/v1.0/me/calendars/AAMkAGYzMjUxMDVhLWZiN2UtNDFhZS1hNGIzLTgxNWM1NWRhOTg5ZQBGAAAAAAAb8huMcDF0TLbNxRV5gbzsBwDfcktLeq_1SrToW8CxgT52AAAAAAEGAADfcktLeq_1SrToW8CxgT52AAAAABHkAAA=/events?$top=20&$skip=20",
  "earliestEventSync": 800596800000,
  "latestEventSync": 800596800000,
  "usersSubscribed": [
    "456e4567-e89b-12d3-a456-426652340000",
    "789e4567-e89b-12d3-a456-426652340000"
  ]
}
</pre>


## Mailbox Object
### Description
This data is used to track the different times of synchronization (earliest and latest item sync) to ensure that we always have all the required email data of our users.

### Where was it acquired
Builtin Bliinx via our own synchronization method, and using the mailbox names/id given by the user's environment.

### Why was it acquired
We get it to synchronize any new emails, or past emails if the company decides to increase the time frame in which it whiches to have their interactions.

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
    <td>The global unique identifier for the mailbox in Bliinx</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 char</td>
    <td>The domain to which the mailbox belongs</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>name</code></td>
    <td>string</td>
    <td><code>inbox</code>, <code>sent</code> or <code>archived</code></td>
    <td>One of the three different possible mailbox</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>isSyncRequired</code></td>
    <td>boolean</td>
    <td></td>
    <td>Tracked variable for scheduled synchronization</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>earliestEmailSync</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of milliseconds since 1970 until the first email sync in the targeted mailbox</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>latestEmailSync</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of milliseconds since 1970 until the last email sync in the targeted mailbox</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>usersSubscribed</code></td>
    <td>string[]</td>
    <td>Size or array > 0</td>
    <td><code>id</code> of users that have access to said mailbox for the synchronization</td>
    <td>Yes</td>
  </tr>
</table>

### Exemple
<pre>
{
  "id": "123e4567-e89b-12d3-a456-426652340000",
  "domain": "your.company.domain.com",
  "name": "inbox",
  "isSyncRequired": true,
  "earliestEmailSync": 800596800000,
  "latestEmailSync": 800596800000,
  "usersSubscribed": [
    "456e4567-e89b-12d3-a456-426652340000",
    "789e4567-e89b-12d3-a456-426652340000"
  ]
}
</pre>


## User Object
### Description
The users are the member of an organization that used a Bliinx subscription.

### Where was it acquired
There are two ways of acquisition. The first would be through login, where a user would sync his Outlook account to our Bliinx application. The second way would be by scanning a user's inbox and finding a recipient that would have the same domain (thus making this recipient an unactivated user until he logs in).

### Why was it acquired
It was acquired in order to acquire all the information needed for the app to show interactions, to track the users' behavior, and understand where they get the value from Bliinx and to show them as colleagues in their organization's environment.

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
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The domain to which organization this contact belongs to</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>firstname</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The firstname of said contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>lastname</code></td>
    <td>string</td>
    <td>32 characters max</td>
    <td>The lastname of said contact</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>fullname_readonly</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The fullname of the user, should not be modified by the user and should only be used for display and for backend search queries</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>emailAddress</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The business email of said contact</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>jobTitle</code></td>
    <td>string</td>
    <td>64 characters max</td>
    <td>The position of the user in the organization</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>isActivated</code></td>
    <td>boolean</td>
    <td></td>
    <td>If the user has logged in or not (<code>true</code> if he has, <code>false</code> if he didn't)</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>timestamp_creation</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of miliseconds since 1970 until the creation of said contact</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>timestamp_edition</code></td>
    <td>number</td>
    <td></td>
    <td>Amount of miliseconds since 1970 until the last edition of said contact</td>
    <td>Yes</td>
  </tr>
</table>

### Exemple
<pre>
{
  "id": "123e4567-e89b-12d3-a456-426652340000",
  "domain": "my.company.domain.com",
  "firstname": "Jean",
  "lastname": "Attoyan",
  "fullname_readonly": "Jean Attoyan",
  "emailAddress": "jean.attoyan@my.company.domain.com"
  "jobTitle": "CEO",
  "isActivated": true,
  "timestamp_creation": 800596800000,
  "timestamp_edition": 800596800000
}
</pre>


## Email Object
### Description
The email object contains all the required information to provide the user with the interaction information without providing too much information.

### Where was it acquired
From the organization Outlook Exchange of the users that logged in at least once.

### Why was it acquired
It was acquired to show the users interactions and provide business intelligence for the company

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
    <td>The global unique identifier for the email</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 char</td>
    <td>The domain to which the conversation belongs</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>outlookId</code></td>
    <td>string</td>
    <td>Outlook Id</td>
    <td>The id of the email in outlook</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>subject</code></td>
    <td>string</td>
    <td>128 char maximum</td>
    <td>The text subject of the email</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>from</code></td>
    <td>string</td>
    <td></td>
    <td>Sender of the email</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>to</code></td>
    <td>string[]</td>
    <td></td>
    <td>Array of recipient who are considered <b>to</b> in the email</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>cc</code></td>
    <td>string[]</td>
    <td></td>
    <td>Array of recipient who are considered <b>cc</b> in the email</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>bcc</code></td>
    <td>string[]</td>
    <td></td>
    <td>Array of recipient who are considered <b>bcc</b> in the email</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>members</code></td>
    <td>string[]</td>
    <td></td>
    <td>Array of all emails contained in the email, thus the <b>from</b>, <b>to</b>, <b>cc</b> and <b>bcc</b> in the email for reasearch purposes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>conversationId</code></td>
    <td>string</td>
    <td>Outlook Id</td>
    <td>The Id of the conversation provided by Outlook to group emails by their conversation</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>hasAttachements</code></td>
    <td>boolean</td>
    <td></td>
    <td>If the email has attachments or not</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>importance</code></td>
    <td>string</td>
    <td><code>low</code>, <code>normal</code> or <code>high</code></td>
    <td>The email importance</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>sendDateTime</code></td>
    <td>number</td>
    <td></td>
    <td>Time since 1970 until the email was sent in milliseconds</td>
    <td>Yes</td>
  </tr>
</table>

### Exemple
<pre>
{
  "id": "123e4567-e89b-12d3-a456-426652340000",
  "domain": "my.company.domain.com",
  "outlookId": "AAMkAGYzMjUxMDVhLWZiN2UtNDFhZS1hNGIzLTgxNWM1NWRhOTg5ZQBGAAAAAAAb8huMcDF0TLbNxRV5gbzsBwDfcktLeq_1SrToW8CxgT52AAAAAAEGAADfcktLeq_1SrToW8CxgT52AAAAABHkAAA=",
  "subject": "Super email from your colleague",
  "from": "your.first.colleague@your.company.domain.com",
  "to": [
    "your.second.colleague@your.company.domain.com"
  ],
  "cc": [
    "your.boss@your.company.domain.com"
  ],
  "bcc": [
    "your.first.client@client.company.domain.com",
    "your.second.client@client.company.domain.com"
  ],
  "members": [
    "your.first.colleague@your.company.domain.com",
    "your.second.colleague@your.company.domain.com",
    "your.first.client@client.company.domain.com",
    "your.second.client@client.company.domain.com"
  ],
  "conversationId": "BBMkAGYzMjUxMDVhLWZiN2UtNDFhZS1hNGIzLTgxNWM1NWRhOTg5ZQBGAAAAAAAb8huMcDF0TLbNxRV5gbzsBwDfcktLeq_1SrToW8CxgT52AAAAAAEGAADfcktLeq_1SrToW8CxgT52AAAAABHkAAA=",
  "hasAttachements": true,
  "importance": "high",
  "sendDateTime": 800596800000
}
</pre>

## Event Object
### Description
The email object contains all the required information to provide the user with the interaction information without providing too much information.

### Where was it acquired
From the organization Outlook Exchange of the users that logged in at least once.

### Why was it acquired
It was acquired to show the users interactions and provide business intelligence for the company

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
    <td>The global unique identifier for the email</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>domain</code></td>
    <td>string</td>
    <td>64 char</td>
    <td>The domain to which the conversation belongs</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>outlookId</code></td>
    <td>string</td>
    <td>Outlook Id</td>
    <td>The id of the email in outlook</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>organizer</code></td>
    <td>string[]</td>
    <td>size > 0</td>
    <td>The list of email in the given meeting</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>attendees</code></td>
    <td>string[]</td>
    <td>size > 0</td>
    <td>The list of email in the given meeting</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>members</code></td>
    <td>string[]</td>
    <td>size > 0</td>
    <td>The list of email in the given meeting</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>hasAttachments</code></td>
    <td>boolean</td>
    <td></td>
    <td>Tells if the event contains an attachment</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>isAllDay</code></td>
    <td>boolean</td>
    <td></td>
    <td>If the event lasts all day</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>isCancelled</code></td>
    <td>boolean</td>
    <td></td>
    <td>If the event was cancelled</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>isOnlineMeeting</code></td>
    <td>boolean</td>
    <td></td>
    <td>If the event is an online meeting</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>importance</code></td>
    <td>string</td>
    <td><code>low</code>, <code>normal</code> or <code>high</code></td>
    <td>The event importance</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>recurrenceType</code></td>
    <td>string</td>
    <td><code>daily</code>, <code>weekly</code>, <code>absoluteMonthly</code>, <code>relativeMonthly</code>, <code>absoluteYearly</code>, <code>relativeYearly</code></td>
    <td>The type of recurrence of the event. The difference between absolute and relative, is if the event happens on a given date every recurrence (15th day of every month for an absolute exemple) or on a possibly changing date (second friday of every month for exemple)</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>recurrenceRangeType</code></td>
    <td>string</td>
    <td><code>numbered</code>, <code>endDate</code> or <code>noEnd</code></td>
    <td>The type of range of the recurrence</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>recurrenceRangeStart</code></td>
    <td>number</td>
    <td></td>
    <td>The starting of the recurrence range since 1970 in milliseconds</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>recurrenceRangeEnd</code></td>
    <td>number</td>
    <td></td>
    <td>The ending of the recurrence range since 1970 in milliseconds. Depends on the <code>recurrenceRangeType</code>.</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>recurrenceRangeNumber</code></td>
    <td>number</td>
    <td></td>
    <td>The amount of recurrence of the event. Depends on the <code>recurrenceRangeType</code>.</td>
    <td>No</td>
  </tr>
  <tr>
    <td><code>locationName</code></td>
    <td>string</td>
    <td>64 char</td>
    <td>Name of the location where the event will take place</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>startDateTime</code></td>
    <td>number</td>
    <td></td>
    <td>Time since 1970 until the start of the meeting in milliseconds</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td><code>endDateTime</code></td>
    <td>number</td>
    <td></td>
    <td>Time since 1970 until the start of the meeting in milliseconds</td>
    <td>Yes</td>
  </tr>
</table>

### Exemple
<pre>
{
  "id": "123e4567-e89b-12d3-a456-426652340000",
  "domain": "my.company.domain.com",
  "outlookId": "AAMkAGYzMjUxMDVhLWZiN2UtNDFhZS1hNGIzLTgxNWM1NWRhOTg5ZQBGAAAAAAAb8huMcDF0TLbNxRV5gbzsBwDfcktLeq_1SrToW8CxgT52AAAAAAEGAADfcktLeq_1SrToW8CxgT52AAAAABHkAAA=",
}
</pre>