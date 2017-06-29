# Detailed Feature Description

We are seeing that there is a need to support asking the same question(s) an indeterminate number of times within a questionnaire. We can cover this giving support to `begin repeat` and `end repeat` feature in XLSForm's. 


# User Stories

1. **As a data collector I want to be able to record different locations associated with a single party (either an individual or a group) without introducing again the party fields**
    * One example of this would be collecting data related to different parcels belonging to the same landlord (or rented to the same tenant) 

2. **As a data collector I want to be able to record different parties (either individuals or groups) that are related to the same location without introducing again the location fields** 
    * One example of this would be collecting data related with different individuals (or groups) that have different tenure rights over the same parcel (mineral rights, hunting, etc)


Note: there were initially other two user stories covering the cases of having an indefinite number of attributes associated within a specific entity (either location or party), but we decided to skip (by now) these use case because they will mean serious challenges in terms of the data model used in the existing database, and then they will be much harder to implement. Besides that, being able to support nested entities within `repeat`s clauses will bring us a good level of flexibility and it is a good compromise solution. 

Only as informative, we are including here the other two former user stories: 

* **As a data collector I want to be able to collect multiple and undefined (0,1 or more) number of attributes associated within a specific location**
    * One example of this would be to include different points of interest within the same location (marks, roads, etc).  

* **As a data collector I want to be able to collect multiple and undefined (0,1 or more) number of attributes associated within a specific party (either an individual or a group) **
    * One example of this would be to track a number of relevant organizations that an individual has a relation with (that could be 0, 1, or more)




# Requirements

## Supporting `location_attributes` group being nested in `begin repeat` and `end repeat` clauses 

* This is required for User Story 1 
* We should be able to include the `location_attributes` group in the XLSForm nested within `begin repeat` and `end repeat` 


Example: 

```
begin repeat
  begin group  location_attributes
    text       location_name        Name of the location 
    ...
  end group 
end repeat
```



## Supporting `party_attributes` groups nested in `begin repeat` and `end repeat` clauses 

* This is required for User Story 2
* We should be able to include either `party_attributes_default`, and/or `party_attributes_individual`, and/or `party_attributes_group` nested in `begin repeat` and `end repeat` clauses 
* We should not allow to nest more than one `party_attributes` group within a single `begin repeat` and `end repeat`


Example: 

```
begin repeat
  begin group  party_attributes_individual
    date       dob                          Date of birth
    ... 
  end group 
end repeat
```

# Ancillary Information

Syntax details for `repeat`s can be found [here](http://xlsform.org/#repeats). 

We are including here (as a reference for a potential implementation in the future) of the detailed description of the discarded user stories. 


## (DEPRIORITIZED) Supporting `begin repeat` and `end repeat` within `location_attributes` group

* We might be able to support the addition of one or more `begin repeat` and `end repeat` within the `location_attributes` group in the XLSForm 
* Nested `repeat`s are not need but would be a plus

Example: 

```
begin group    location_attributes
 text          location_name        Name of the location
 begin repeat 
     text      point_of_interest    Name of PoI
     ...
 end repeat 
end group 
```


## (DEPRIORITIZED) Supporting `begin repeat` and `end repeat` within `party_attributes` group(s)

* We might be able to support the addition of one or more `begin repeat` and `end repeat` within the `party_attributes_default`, and/or `party_attributes_individual`, and/or `party_attributes_group` groups in the XLSForm 
* Nested `repeat`s are not need but would be a plus

Example: 

```
begin group    party_attributes_individual
 date          dob                  Date of birth
 begin repeat 
     text      organization_name    Name of the organization 
     ...
 end repeat 
end group 
```



