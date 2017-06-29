(WORK IN PROGRESS)

Ability to have and handle multiple questionnaires per project, so data collectors will be able to submit separately different forms updating the same project schema. 

# Detailed Feature Description

Currently Cadasta platform supports only one questionnaire per project, which defines the whole project schema to be used. Implementing multiple forms will also mean that we will have to manage this in a different way, so we will be able to have questionnaires covering only partially the project schema. Then we will allow data collectors to submit "partial" forms covering for instance different stages of collection process, but still having all this information accessible in a single project. 

For tackling this, we will follow the following strategy: 

1. We will still need to first define the complete project schema using a **master questionnaire** which will define all entities and fields to be used in the project, exactly in the same way as we've been doing until now. In other words, the project creation process would not be affected.  
2. After that we will be able to upload **partial questionnaires** (that should be compatible with the project schema) that will be attached to the project, so data collectors will be able use these partial forms either to create new records or update existing ones. 
3. We need to define a mechanism in the partial forms to indicate that the submission of the form will create a new record or update an already existing one. We need to decide whether this mechanism (a flag in the form perhaps?) could change dynamically per form submission (the data collector answering a question about creating a new record or updating an existing one), or on the contrary we better use each partial form to create a new form or to update it, but not both (so there would be some partial forms specifically designed for creating new records, and other partial forms to update existing records). 
4. In case of updating an existing record, we need to define one or several unique ids (per location? per party? for any of them?) to univocally identify which record we will be updating
5. When updating a record through a partial form submission, there should be a mechanism in the platform to check if that record already exists or not (with the unique id). If it exists the record should be updated. If it doesn't exist, we would need to return an error so data collector will known that this record is not in the platform. 
6. Typical unique ids used by data collectors are national ids, mobile numbers, etc. 



# User Stories

- As a project manager I want to ...
- As a project manager I want to ...
- As a project manager I want to ...
- As a project manager I want to ...

# Requirements

## Creating project schema

1. Lorem Ipsum 

# Ancillary Information

# Wireframes
