Welcome to the BomberBOTGameServer wiki!

API:

int echo(String Message);
* String Message: the echo message you want
* Return value: error code

int match(String ID, String Password);
* String ID: Id
* String ID: Password

This API will login or register, then into pair pool match your new opponent.
This API return at pair success! your can use getMap() to get the game map

Note: If your id doesn't exist in server, server will register id and password