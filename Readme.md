## Overview

Firebase Object is a library used to abstract database logic out of your application. This allows you to have models persist without any extra work.


## Classes


#### FirebaseObject

FirebaseObject is a convenience class that inherits all behaviour of `Savable` `Loadable` and `Deletable`

#### Savable

##### Overview

Allows a model to be saved to firebase

##### Methods

To save the objects data you can call the `save` method on a subclass of this class and it will save the `data` property to firebase.

Prior to saving `willSave` is called, and after saving `didSave` is called. These two methods can be overridden to perform an action at either point.

#### Deletable

##### Overview

Allows a model to be deleted from firebase

##### Methods

To delete the objects from firebase you can call the `delete` method on a subclass of this class and it will remove the record.

Prior to saving `willDelete` is called, and after saving `didDelete` is called. These two methods can be overridden to perform an action at either point.

Before saving `shouldDelete` is called to verify the delete should happen. In this base class this always returns true but you can override that to perform extra logic there.

#### Loadable

##### Overview

This class is for loading information from firebase. This includes loading the object itself, its children, or any other associated objects.

##### Properties


##### Methods
