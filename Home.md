# Welcome to the BomberBOTGameServer wiki!
***

## API:

### 1. String echo(String Message);

This API will return the message you input.

* Input
      
      String Message: **the echo message you want**

* Output

      Return value: **the return message**, **the error code**

### 2. int match(String ID, String Password)
This API will login or register, then into pair pool match your new opponent.

This API return at pair success! your can use getMap() to get the game map

* Input
      
   String ID: **Id**

   String Password: **Password**

* Output

      Return value: **Map**, **Message**, **Errorcode** and **PlayerMark**

Note: If your id doesn't exist in server, server will register id and password

### 3. int move(String inputID, String inputPW, int inputMove, int putBombFlag)
This API will return the game map, if match() success.

* Input
      
   String ID: **Id**

   String Password: **Password**

   int inputMove: **Direction**

        int Move_Wait =   0x0000;
        int Move_Up = 	0x0001;
        int Move_Down =	0x0002;
        int Move_Left =	0x0004;
        int Move_Right =	0x0008;

   int putBombFlag: **put bomb before or after move, even not put bomb**

        int NotPutBomb = 	  		        0x0000;
        int putBombBeforeMove = 	  		0x0010;
        int putBombAfterMove =  	  		0x0020;

* Output

      Return value: **Map**, **Message**, **Errorcode**, **GameEnd** and **PlayerMark**

      Note: If GameEnd is true, this api will return one more value **GameResult**
