## Overview

Firebase Object is a library used to abstract database logic out of your application. This allows you to have models persist without any extra work.


## Classes


#### FirebaseObject

FirebaseObject is a convenience class that inherits all behaviour of `Savable` `Loadable` and `Deletable`

#### Savable

##### Overview

Allows a model to be saved to firebase

##### Properties

`data` - JSON data that is saved to firebase.

##### Methods

`save` - saves the contents of the `data` property to firebase.

`willSave` - Does nothing in the base class, is called prior to saving.

`didSave` - Does nothing in the base class, is called after saving.

#### Deletable

##### Overview

Allows a model to be deleted from firebase

##### Methods

`delete` - Removes the object record from firebase.

`willDelete` - Does nothing in the base class, is called prior to deleting.

`didDelete` - Does nothing in the base class, is called after deleting.

`shouldDelete` - Is called to verify the delete should happen. In this base class this always returns true but can override that to perform additional logic.

#### Loadable

##### Overview

This class is for loading information from firebase. This includes loading the object itself, its children, or any other associated objects.

##### Properties

`childTypes` - An array of classes that are children of the current class.

`children` - JSON indexed by ID of all child objects loaded for the given object.

`associatedObjectTypes` - An array of classes that are associated with the current class (Have a linked ID).

`associatedObjects` - JSON indexed by ID of all associated objects loaded for the given object.

##### Methods

`loadAllOfType` - 