### The protocol

`GET /18_http.html HTTP/1.1`

`GET` is the method of the request

- GET means that the user wants to get the specified resource
- DELETE to delete a resource
- PUT to create or replace a resource
- POST to send information to it

`/18_http.html` is the path of the resource

`HTTP/1.1` is to indicate the version of the HTTP protocol it is using

The server will then response with a status code

`HTTP/1.1 200 OK`

- Status code starting with **2** indicate that the request succeeded
- Status code starting with **4** mean there was something wrong with the request
- Status starting with **5** mean an error happened on the server and the request is not to blame

### Fetch

Fetch is the interface through which browser JavaScript can make HTTP requests.

Calling fetch returns a promise that resolves to a `response` object holding information about the server's response. 

The first argument to fetch is the URL that should be requested, if the URL doesn't start with a protocol name, it is treated as relative. When it starts with a `/` it replaces the current path.

### HTTP sandboxing

Making HTTP requests in web page scripts raises concerns about security. Include `Acces-Control-Allow-Origin: *` in the header of a server to explicitly indicate to the browser that it is okay for the request to come from another domain.

### Communication between client-side and server-side

Remote procedure calls is a commonly used model. In this model, communication follows the patterns of normal function calls. 

### Form fields

Forms were originally designed for the pre-JavaScript Web to allow web sites to send user-submitted information in an HTTP request. This design assumes that interaction with the server always happens by navigating to a new page. HTML can represent various types of form fields. Text fields, checkboxes, multiple-choice fields and file pickers. Such fields can be inspected and manipulated with JavaScript.

### Storing data client-side

The `localstorage` object can be used to store data in a way that survives page reloads. This object allows you to file string values under names. A value in `localStorage` by a given website can, in principle, be read (and overwritten) only by scripts on that same site.