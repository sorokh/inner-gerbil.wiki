# Roles
* Currently roles are derived from party relationships. 
* A Party can be marked as superadmin
    *  A superadmin has the right to do some actions that are not allowed under the regular relationship derived rights.

# Entity Access Rules
## Parties
###  Persons:
 * Anyone can create an account (Person)
 * A Person can update his own account
 * A Person can delete his own account
 * Anyone can read a Person if he is part of the same group or grouphierachy as this person

_Probably we may need some administrative access support_

### Group:
 * Anyone can create a group
 * Any admin of a group can update the group
 * Anyone can read a Group.

### SubGroup:
 * Only the admin of a group can create a subgroup! Remark that ideally a subgroup can only be created in batch with the creation of the relationship with its parent group
 * Any admin of a subgroup or admin of the hierachical parent groups can update a subgroup.
 * Anyone can read a SubGroup? 

### Connector Groups

### Organization