# User-Model
## Creating an instance of a user
You can create the user by offering a database instance in the constructor or defining it afterwards
### Version one (simplest)
    $user = new User([DATABASE_INSTANCE]);
### Version two ("complex")
    $user = new User();
    $user->setDatabase([DATABASE INSTANCE);
## Adding a user
    $user->addUser([USERNAME],[PASSWORD],[PRENAME],[NAME]);
## Selecting a user 
It's possible to select a whole user-entity by user-id or username. Returns only a resultset at the moment.

    $user->selectUserByName([USERNAME]);
    $user->selectUserById([ID]);
## Deleting a user
    $user->deleteUser([ID]);
## Updating a user
Each parameter unless the id is optional. If u don't need the first but the second or the third for example, then place empty string-containers as placeholders in the method-call

    $user->updateUser([ID],[USERNAME],[PASSWORD],[PRENAME],[NAME]);
## Verifing a user (Login)
Returns a boolean

    $user->verifyUser([USERNAME],[PASSWORD_CLEAR]);