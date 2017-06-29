Ability to do search queries and filters, and to present the records (either on a list or a map) that match these queries.  


# Detailed Feature Description

In a first stage this feature will be implemented only at a project level, so project users will be able to search and filter results for records contained in that project (for now, not at organization or platform level). 

Searches could range from very simple single text queries, to multi-field searches filtering by dates, or with `select_one` or `boolean` fields for instance. 

We will be following first a simple intuitive format for the text based queries, and we will progressively introduce more syntax complexity. In a first step, searches will be done using a **search box**. In a later stage we will be providing an "Advance Search" specific page where we can include more logic in the searches and filters, and in a more user friendly way. 

Examples of simple search box queries: 

- Query searching all records with any text-based field matching a word: **John**
- Query searching all records with text-based fields matching several words (could be in different fields, default search operator is **AND**): **John Texas**
- Query searching all records with text-based fields matching an exact sentence using quotation marks: **"John Travolta"**
- Combination of the above: **"John Travolta" Texas**
- Instead of the default AND search operator, we can use OR instead: **"John Travolta" OR "Robert de Niro"**

We can also create more powerful queries with a bit more of syntax complexity: 

- For text based queries, specifying the (text-based) field name defined in the questionnaire. Example for all records with 'city' matching with "Austin", and any other field matching with "Robert": **city:Austin Robert**
- Or including other non-text based fields (such as `boolean`, `date`, `integer`, etc): **gender:male dob>1981-09-05 John**

And so on. Results will be presented both on the map and on a list of locations. For simplicity, results will be always shown ordered by locations and not by parties (although the search queries will affect to the fields in any entity type). 

The main inconvenient about this syntax is that the user needs to know both the syntax defined and the field names for creating the more complex queries (and then, it'd be not very accessible to the less technical users). For making these complex searches easier for the user, we will create a new "Advanced search" section from which users could select the fields (from the project data schema) to use for search and filtering. Requirements and wireframes for this will be developed in a second stage. 

This feature should be available for project users, and for public users in the case of public projects. Permissions needed to see search results would be *SU.List* permissions. 


# User Stories

- As a project/public user I want to run text-based queries for any text field including `text`, `select_one` and `select_multiple` types
- As a project/public user I want to run text-based queries for specific fields in the project schema
- As a project/public user I want to run queries for `integer`, `decimal`, `date`, `dateTime`, `time` and `boolean` types
- As a project/public user I want to see the set of records matching the query both on a map and on a list of records
- As a project/public user I want to access to the location detail clicking on the location entities shown on the map or on the list of results.  
- As a project/public user I want to export query results in a *.csv* file

# Requirements

## Text-based queries 

**As a project/public user I want to run text-based queries for any text field including `text`, `select_one` and `select_multiple` types**

- These text-based queries will also apply to `select_one` and `select_multiple` types, meaning that the words used in the search query will be matched against the different choices names defined in the `name` column of `choices` tab for the `select_one` and `select_multiple` types.  
- Default search operator will be **AND**. User could specify this operator in any case (not case sensitive) between two search words separated by blanks (i.e. "john and london" is equivalent to "john london")
- User could also specify the **OR** operator (again not case sensitive) in the same way (example: **john or peter**). 
- **AND** and **OR** operators will have the same precedence when combined in a single query, and left-associativity will be considered (i.e. left-to-right). 
- Double quotation marks (i.e. "text") will be used to query for exact phrases. 
- All search words will be case insensitive 

Some examples of text-based queries are:
 
- **John** will query all records with text fields containing the word *John* 
- **"John Walker"** will query all records with text fields containing the exact sentence "John Walker" (case insensitive)
- **John "New York"** will query all records with text fields containing both John and the exact sentence "New York". 
- **Pamela female "New York" or boston** will search all records containing a text field matching with "Pamela", another text field matching with "female", and another text field matching with either "New York". Or just the records containing the word "Boston" (left-to-right). 

## Text-based queries for specific fields

**As a project/public user I want to run text-based queries for specific fields in the project schema**

- Users will be able to specify the field name to consider when creating a query, writing down the field name followed by colon (:) and the word to search (i.e. field_name:text). 

Some examples of these are: 

* **name:John city:"New York"**, querying all records that "name" field matches with "John" **and** "city" matches with "New York"
* **name:John or city:"New York"**, querying all records that "name" field matches with "John" **or** "city" matches with "New York"
* **John gender:male or city:"New York"**, querying all records that fulfil at least one of these conditions (because of "or" and left-right associativity):
1. Any text-field matches with "John", **and** gender is "male"
2. "city" field matches with "New York"
 
## Number-based queries for specific fields

**As a project/public user I want to run queries for `integer`, `decimal`, `date`, `dateTime` and `time` types**

We will be following [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) for timestamp types. Summary of date and time formats considered: 

- YYYY
- YYYY-MM
- YYYYMM
- YYYY-MM-DD
- YYYYMMDD
- hh:mm
- hhmm
- hh:mm:ss
- hhmmss

When building a query involving timestamps, we need to specify the field name followed by the operator. Supported operators are: 

- **=** (equal to). Example: "dob=1987"
- **>** (greater than). Example: "dob>1987"
- **>=** (greater or equal than). Example: "dob>=1987"
- **<** (less than). Example: "dob<1987"
- **<=** (less or equal than). Example: "dob<=1987"
- **<>** or **!=** (not equal to). Example: "dob<>1987"

The same operators, following the same notation, will be used for `integer` and `decimal`. 

## Search box

A search box would be integrated in the project view, in a first stage (we will discuss later on the advance search feature). In a second stage auto-suggestions will be shown to the user, after a minimum of 3-4 characters being introduced and for the records matching the mandatory fields. Again, see [the wireframes](https://drive.google.com/file/d/0BzpiEtMtHC3rVFlVelgzNHBxaUk/view) for details. 

## Presentation of search results

For details, please refer to [the wireframes](https://drive.google.com/file/d/0BzpiEtMtHC3rVFlVelgzNHBxaUk/view). 

The results will be presented in tabs distinguishing among: 

- All results
- Locations
- Relations
- Parties
- Resources

Matched fields will be highlighted. 

Based on the active tab, some pre-defined filters will be shown on the right panel (location type, party type, relation type). 

## Access to the details of each result

Clicking on each of the records shown in the list of results will open the location (i.e. the overview tab, as it is currently implemented on the platform when clicking on a spatial unit), the relationships tab for the relations, and a new party section for checking the party details (see wireframes). 

## Exporting search results

- The user should be able to download the results from queries in a *.csv* format. 

# Implementation details

We will be using [Elasticsearch](https://en.wikipedia.org/wiki/Elasticsearch), an open-source search engine that works with [Lucene Syntax](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html) which matches pretty well with the syntax suggested in the user stories. 

## Infrastructure

We will have three isolated clusters: staging, demo and platform. 

## Elastic Search Data Structure

As search queries will be executed by project, then each project will have their own ES index. This will allow to do a fine-tune per project if needed. Each class of records (location, party, 3 types of relationships) be implemented as an ES type. 

## Data Flow

We will be implementing a search index batch update daemon to update the index after updates. See [issue #908](https://github.com/Cadasta/cadasta-platform/issues/908) for a very detailed explanation. The reason to do this asynchronously is because it is an expensive operation. 

Including here some of the information discussed in GH: 

1. The daemon must expose a simple HTTP API that can be accessed by the platform for the latter to push metadata on records/resources that were updated. There should also be API endpoints so that the platform can inform the daemon on which projects are existing and active so that the daemon can manage its queues.
2. In the short term, the daemon can run on the same network node that runs the platform. In the long term, the daemon can run on a separate node if performance is an issue.
3. In the short term the queues can be stored in-memory. In the long term, these queues can be stored in the database if performance is an issue.
4. The batch update operation needs to be run periodically on each project's queue. The update interval should be specific to and configurable per project, depending on the amount of data and any existing conditions. For example, if a project is currently having an import operation, then the update operation can be suspended until after the import is finished. Some feasible intervals are between 5 minutes to 1 hour.
5. Because ES accepts searchable documents to be indexed as JSON, the daemon needs information about how to serialize the records/resource metadata into JSON. So it would be nice if the daemon can reuse the platform DRF JSON serializers.
6. The daemon code may be a separate GH repository if that makes sense.

The details about how to recreate index in one or several projects can be checked [in issue #909](https://github.com/Cadasta/cadasta-platform/issues/909)

## Making Queries

Any query language we expose in the UI needs to be translated into the [ES query language](https://www.elastic.co/guide/en/elasticsearch/reference/current/_introducing_the_query_language.html), but this should be pretty easy to implement. Pagination is also supported by ES, but because ES does not maintain state across API accesses, it is possible that data would be inconsistent when the user pages through the search results (a newly added record could appear in the results) or subsequently exports the results into an Excel file. 


# Ancillary Information

Related open issues in GitHub: 

- Records search feature (epic): [issue 825](https://github.com/Cadasta/cadasta-platform/issues/825)
- Text-based queries: [issue 826](https://github.com/Cadasta/cadasta-platform/issues/826)
- Text-based records search queries for specific fields: [issue 827](https://github.com/Cadasta/cadasta-platform/issues/827)
- Number-based records search queries (for integer, decimal, and date/time types): [issue 828](https://github.com/Cadasta/cadasta-platform/issues/828)
- Presentation of records search results: [issue 829](https://github.com/Cadasta/cadasta-platform/issues/829)
- Export results from records search query in xlsx format: [issue 830](https://github.com/Cadasta/cadasta-platform/issues/830)
- Implement a search index batch update daemon: [issue 908](https://github.com/Cadasta/cadasta-platform/issues/908)
- Implement a search reindex management command: [issue 909](https://github.com/Cadasta/cadasta-platform/issues/909)
- Implmenet a mock ES cluster for testing purposes: [issue 910](https://github.com/Cadasta/cadasta-platform/issues/910)

External references: 

- [Elasticsearch](https://en.wikipedia.org/wiki/Elasticsearch)
- [Lucene Syntax](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html)


# Wireframes

Link to the wireframes can be found [here](https://drive.google.com/file/d/0BzpiEtMtHC3rVFlVelgzNHBxaUk/view). 

