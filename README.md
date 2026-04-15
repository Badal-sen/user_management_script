# User Management Script

## Description
This shell script allows the user to create, delete, and check Linux users.

## Features
- Create a new user
- Delete an existing user
- Check user information
- Uses simple menu options
- Beginner-friendly Linux automation script

## Script Code

```bash
#!/bin/bash

echo "1. Create User"
echo "2. Delete User"
echo "3. Check User"
read choice

if [ $choice -eq 1 ]
then
    echo "Enter username:"
    read username
    sudo useradd $username
    echo "User created successfully"

elif [ $choice -eq 2 ]
then
    echo "Enter username:"
    read username
    sudo userdel $username
    echo "User deleted successfully"

elif [ $choice -eq 3 ]
then
    echo "Enter username:"
    read username
    id $username
fi
