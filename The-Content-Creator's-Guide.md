# The Content Creator's Guide

## Permissions

### Teams and users 

There are users and teams in the system. A user can get access to multiple teams. Teams can also get access to other teams.  Both teams and users can get access to content. 

### Aliases

An alias is a shared identity that share some attributes with a user. Teams and users can be given access to it. An alias can become part of a team. It can also be given access to and be marked as the creator of the content. 

### Visibility and access level

All content, users and teams have an access level and visibility value.

A user or team has to have their access level equal to or greater than the content access level to to be able to access it. 

A user or team has to have an access level equal to or greater than the content visibility to be able to see it. This is used to hide that some specific content exists but still allow the user or team to get access to it through other means.

All of the above applies to content also apply to users and teams.

### User/alias access

One or more users can be given access to the content. This allows them to retrieve it. The users can also be set as administrators of the content, allowing them to modify and remove it. 

This overrides the access level requirement. The access level of a user is ignored when the user is given explicit access to the content.

### Team access

One or more teams can be given access to the content. This allows all users who are part of the team to retrieve it. The teams can also be set as administrators of the content, allowing all the team members to modify and remove it. 

This overrides the access level requirement. The access level of a user is ignored when the user is given explicit access to the content.

### Ban

Users and teams can be banned from accessing content. They will not be able to retrieve nor see the content.

### Public access

Content can be set as public. Public content can be retrieved by all teams and users with high enough access level.

A user or team will still be required to be an administrator to modify or remove the content. Banned users and teams will not be able to access nor see the content. 

### Owner

Each created content has an owner. An owner can be either a user or a team. The owner will always have full (admin) access to the content and can not be banned from it. 

The owner cannot be changed after the content has been created. 

### Micromanagement

There is some content that contains other content, such as a chat room with messages in it. The access set on the room is per default set on all i the messages sent to it, but it is possible to set it on specific messages. This could be used to hide only specific messages from a user that is following a room. 

This applies to all the different types of content. 

### Listing content

Only visibility and access level apply when a user is retrieving a list of one type of content.

Example:

A user retrieves a list of all available documents. The user is only able to see the titles of the documents and who created them, but they would need more permission to actually open any of them. 

## Time

### Creation

All the content store the date when it was created. 

### Modification

All the content store the date when it was last modified. This will automatically be updates on modifications of the content. 

## Custom values

### Owner alias

An alias can be set as the owner of the content. This alias will override the normal owner when the content is retrieved by other users or teams. 

The owner alias is stored separately from the owner in the content. The owner alias can be updated after the content has been created.

Example:

The user “anna” creates a document and chooses to create it under the alias “sun.” “Sun” would be the name that is shown as the creator of the document, but it is “Anna” who has full access to it.

### Modification date

A custom date for when the content was last updated can be set. This date will be used when users or teams retrieve the content. It will also be used when sorting the content by when it was last updated. 

The custom last updated date is stored separately from the true one. 

Example:
A document is updated at 12th December 2017. A user decides to enter a custom date of 10th December 2017. 10th December is the date that would be shown as the date when the document was last updated. 

### Creation date

A custom date for when the content was created can be set. This date will be used when users or teams retrieve the content. It will be used when sorting the content by when it was last updated. 

Example:
A chat message is sent at 12th December 2017. A user decides to enter a custom date of 10th December 2017. 10th December is the date that would be shown to all the users who received the message. 