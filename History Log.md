Ability to store versioning information for the different entities:

- Parties
- Relationships
- Locations
- Resources
- Projects 
- Organizations
- Users

Associated with the different possible events: 

- Creation
- Update
- Deletion
- Archive
- Unarchive

We will not consider the read/view/list type of events. 

There would be two phases for the versioning: 

- In the *first phase*, we will be just storing timestamp information for the different events and the user that performed the action
- In the *second phase*, we will implement a full versioning system, storing detailed information related to the changes performed and offering roll back functionalities to project managers and organization administrators. 

These requirements only apply to first phase. 


# Detailed Feature Description

For the following events, the timestamp and username (who performed the action) should be stored: 

- *Organizations*
    + `org.create`
    + `org.update`
    + `org.archive`
    + `org.unarchive`
    + `org.users.add`
    + `org.users.edit`
    + `org.users.remove`
- *Projects*
    + `project.create`
    + `project.update`
    + `project.archive`
    + `project.unarchive`
    + `project.download`
    + `project.import`
    + `project.users.add`
    + `project.users.edit`
    + `project.users.remove`
- *Users*
    + `user.create`
    + `user.update`
- *Parties*
    + `party.create`
    + `party.delete`
    + `party.update`
    + `party.resources.add`
    + `party.resources.remove`
- *Spatial units*
    + `spatial.create`
    + `spatial.delete`
    + `spatial.update`
    + `spatial.resources.add`
    + `spatial.resources.remove`
- *Tenure relationships*
    + `tenure_rel.create`
    + `tenure_rel.delete`
    + `tenure_rel.update`
    + `tenure_rel.resources.add`
    + `tenure_rel.resources.remove`
- *Resources*
    + `resource.add`
    + `resource.edit`
    + `resource.archive`
    + `resource.unarchive`

Please note that we have not considered questionnaires as they cannot be edited right now, or party or location relationships (i.e. party-to-party or location-to-location relationships) as they have not been implemented yet. The former list should be updated when these will be implemented. 


# User Stories

Phase 1: 

- As a project manager, I want to record the timestamp and username related to the events associated with projects, parties, spatial units, tenure relationships and resources, so they can be accessed later on
- As an organization administrator, I want to record the timestamp and username related to the events associated with organizations, so they can be accessed later on
- As a user, I want to record the timestamp and username related to the events associated with my user account, so they can be accessed later on

Phase 2 or later: 

- As a project manager, I want to record a full versioning related to the events associated with projects, parties, spatial units, tenure relationships and resources, so they can be accessed later on
- As an organization administrator, I want to record a full versioning related to the events associated with organizations, so they can be accessed later on
- As a user, I want to record a full versioning related to the events associated with my user account, so they can be accessed later on
- As a project manager, I want to be able to roll back the changes committed related with projects, parties, spatial units, tenure relationships and resources 
- As an organization administrator, I want to be able to roll back the changes committed related with organizations


# Requirements

See Detailed Feature Description section above. 

# Ancillary Information


# Wireframes

Not needed for phase 1. The information will be exposed via dashboards (project dashboard, user dashboard and organization dashboard). 
