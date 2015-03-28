## Basic CRUD application

All views are configured using attributes in the model components.

### List view

There are two types of lists, a paging list, and a tree view.

#### Paging list view

The list is built using cfm templates found in /common/views/elements (called using fw/1's view() method) and can be overridden using methods in your own custom controller. Explained below is the default way it works:

The views are called in a hierarchy and each level can be customized using own templates:

* common:elements/list
  * common:elements/table
    * common:elements/line
      * common:elements/fielddisplay (called multiple times, once for each field)

#### Tree view

(coming soon)