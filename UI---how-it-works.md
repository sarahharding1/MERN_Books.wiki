ACCESS
The app may be accessed from my local machine using the URL http://localhost:3000

NAVIGATION
The navbar contains the links to components. When the client clinks on one they are performing client side routing, changing the url to whatever the component is named and loaded into the SPA (single page application).

CREATE
The client has permission to create a new book. This data is imported into the database, and read by the server listening at localhost:4000

READ
The client can view the books that are already in the database, using cards the books are displayed and can be read

EDIT
the client has the ability to edit each value by clicking the edit button in the read component

DELETE
The client can permanently remove the book from the collection. This removes it from the database, not just the read component.

SEARCH
The client can use the search link in the navbar to navigate to that component, but there is no functionality on it so nothing will happen. This is something I want to work on in the future and get it to work. 