## Anatomy of an endpoint ##

API endpoints are implemented as a collection of components which work together to
return the requested API object to the requesting client. The components of an endpoint
are documented and explained in this section.

For a simple example of how to implement a new endpoint, see [the /campaigns/:id/candidate pull request](https://github.com/Lever-age/api/pull/32/files)

### API Object ###

The API object itself is simply an object which defines the properties specified by the
[[interface specification|Interface]]. API objects serve only as data containers, and do
not define any methods (with the exception of a toJSON method, though in most cases 
defining that method is not necessary either).

### Storage object ###

The storage object is responsible for fetching the data needed to instantiate a API object,
instating the object, and invoking the processing method passed to it by its caller.

### Controller ###

The controller is a function which is responsible for collecting inputs from the requestor,
passing the requestor's inputs to a fetch method of a storage object, and returning the API
object instantiated by the storage method to the requestor
