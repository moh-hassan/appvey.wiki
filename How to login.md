 To run any command, user can enter the options ```-t, --token``` with the appveyor token and the option ```-a,--account``` with appveyor account

 ### Example
 ```
 -t 1yqFlMe3hmqe9aADccIsjXM12 -a myaccount
 Or
 --token 1yqFlMe3hmqe9aADccIsjXM12 --account myaccount
 ```

### Alternative methods to enter Appveyor token:
- use ```@path/to/my_token.txt``` , if the token is stored on disk in a file named ```my_token.txt``` 
```
--token @path/to/my_token.tx
```

- Use dash symbol ```-``` to enter token from keyboard. The token is hidden and it is displayed as star *
```
--token -
```
The message "Enter token:" is displayed to enter token. you can use backspace to remove char

```
Enter token:***************
```
- use pipe input 

if user  can get the token from an application that store and retrieve passwords and dump the token in console, use dash ```-``` as a value

```
mystore.exe | appvey --token -
```

- If the token is stored in environment variable ```APPVEYOR_TOKEN``` , user need not to enter the token for any command.
This help in auto logging 


**Note:**

If user prefer to auto logging without entering token and account every time, create the next environment variables:

```
APPVEYOR_TOKEN
APPVEYOR_ACCOUNT
```

### How to auto create the environment variables:
- Run the command: ```config``` to create environment variables which enables user to auto login each time to run any command.

```
appvey config -t 1yqFlMe3hmqe9aADccIsjXM12 --account my_account
```
The  environment variables are stored in the user profile.

## Manually creating the environment variables

- In windows

 edit the system environment variables->user profiles and create the variables.

Or, by running the command from cmd terminal:

```
setx APPVEYOR_TOKEN "my-token"
setx APPVEYOR_ACCOUNT "my-account"
```

- In Linux

If you are using bash, ash, ksh or some other Bourne-style shell, you can add
```
APPVEYOR_TOKEN="1yqFlMe3hmqe9aADccIsjXM12"; export APPVEYOR_TOKEN
APPVEYOR_ACCOUNT="1yqFlMe3hmqe9aADccIsjXM12"; export APPVEYOR_ACCOUNT
```
in your .profile file (${HOME}/.profile). This is the default situation on most Unix installations.
