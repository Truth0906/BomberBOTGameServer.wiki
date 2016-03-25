# Welcome to the BomberBOTGameServer wiki!
***

## API:

### 1. String echo(String Message);
* Input:
* * String Message: the echo message you want
* Output
* * Return value: the return message


This API will return the message you input.

2. int match(String ID, String Password);
   String ID: Id
   String ID: Password
This API will login or register, then into pair pool match your new opponent.
This API return at pair success! your can use getMap() to get the game map
Note: If your id doesn't exist in server, server will register id and password

3. int[][] getMap()
This API will return the game map, if match() success.

4. int getErrorCode()
This API will return error code. You can check anytime.

6. int getErrorMessage()
This API will return error message. If some error occur, you can check for the reason.
***

***

***
