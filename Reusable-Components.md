Reusable components are defined here and will be used throughout the platform.

## Single organization or project page navigation stucture

* [Wireframe](https://drive.google.com/file/d/0BzpiEtMtHC3rZVlLb3QxNWVrejg/view)

## Keyword Search

* [Wireframe](https://drive.google.com/open?id=0BzpiEtMtHC3rVzlzYUhhU09kSmM)

Keyword search box above and left of data table. Inputting keyword and hitting enter will update data.  After a keyword search, the search term remains in the search box with a clear icon to the right. By selecting the clear icon, it deletes the search term and returns the data to its initial state.

The initial page will show an empty keyword search input field with the placeholder text "search" and search icon.

## Sorting

* [Wireframe](https://drive.google.com/open?id=0BzpiEtMtHC3rM3ZhLWFqQUpGY1E)

Sorting will occur by selecting the column header. This will filter data in the table ascending that column. Selecting the column header again will toggle the data to be sorted descending and will change the caret to pointing down. 

The initial table view should show the data sorted ascending by the first data column.

## Filtering

* [Wireframe](https://drive.google.com/drive/u/0/folders/0BzpiEtMtHC3rLTZHOGVCYUUyQWs)

Filter icons will display to the right of pre-defined columns. Selecting the filter icon opens a popover with a search box and checkbox list to filter criteria.  Multiple selections are allowed.  The initial view should show all options checked in scrollable list. Searching for keyword term dynamically displays checkbox options that match criteria. The select all link checks all boxes.  The clear link deselects all checkboxes. The apply button closes the popover, shows a changed filter icon, and changes the contents of the data shown.

To clear a filter, open the filter popover and select the cancel button.

The initial view should have the filtering area hidden with the gray filter icon showing in available column headers.

## Pagination

* [Wireframe](https://drive.google.com/open?id=0BzpiEtMtHC3raEctZ2tweEN6blE)

Under the data table to the left will display the number of records showing and the total number of records.  To the right of this will be a dropdown control to allow the user to control the number of records displayed per page.  The default value will be 10 with options to select 25, 50, or 100.  

To the right is a page input and total number of pages. A user can use the text input to go directly to a specific page.  All the way to the right is a page stepper to allow for one page previous/next buttons.

The default values will be 10 records displayed per page with user on page 1.
