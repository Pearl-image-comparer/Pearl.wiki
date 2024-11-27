Admin password is Argon2 hashed string so you must generate it using some tool. Probably the easiest way to do that is by using the "argon2" library used by this project. Navigate to the project root and make sure you have everything installed by running the command `npm install`. Next you should start the Node.js interpreter by simply running `node`. The do the following:

```node
Welcome to Node.js v20.18.0.
Type ".help" for more information.
> const argon2 = require("argon2")
undefined
> await argon2.hash("password123")
'$argon2id$v=19$m=65536,t=3,p=4$6ZXXHjVNvtqD4Y8cRTxY3w$1+LHMBmEW1PTPx2wisJHh22qDST5fAqNKun/do1yEoQ'
> 
```

Then copy the generated hash and put it into your `.env` file like so:

```env
ADMIN_PASSWORD="\$argon2id\$v=19\$m=65536,t=3,p=4\$6ZXXHjVNvtqD4Y8cRTxY3w\$1+LHMBmEW1PTPx2wisJHh22qDST5fAqNKun/do1yEoQ"
```

> [!NOTE]
> Make sure to escape all dollar '$' signs by adding backslash '\\' before them.

You may also want to set the cookie secret used to manage sessions. This is not strictly necessary as the server will generate one for you automatically if you haven't specified it manually. Nonetheless, it's still recommended to set it manually. You may generate whatever random sequence you deem appropriate and the set it into your `.env` like this:

```env
COOKIE_SECRET="a856dbee00d73cd325edc93997feae10"
```