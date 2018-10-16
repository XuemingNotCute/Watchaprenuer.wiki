------  
[MENU]

#### 1.Login


**/user/login.do**  Post (code requires using post method to request), we should also open get method for easily debug

> request

```
username,password
```
> response

fail
```
{
    "status": 1,
    "msg": "wrong password"
}
```

success
```
{
    "status": 0,
    "data": {
        "id": 12,
        "username": "aaa",
        "email": "aaa@163.com",
        "phone": null,
        "role": 0,
        "createTime": 1479048325000,
        "updateTime": 1479048325000
    }
}
```


-------

#### 2. Register
**/user/register.do**

> request

```
username,password,email,phone,question,answer
```


> response

success
```
{
    "status": 0,
    "msg": "Verified successful"
}
```


fail
```
{
    "status": 1,
    "msg": "User already exists"
}
```


--------

#### 3. Check if the username is valid

**/user/check_valid.do**

/check_valid.do?str=admin&type=username (This is checking the username )



> request

```
str,type
Str can be a username or an email. The corresponding type is username and email.

```

>response

success
```
{
    "status": 0,
    "msg": "Verified successful"
}

```

fail
```
{
    "status": 1,
    "msg": "User already exists"
}

```


-----------


#### 4. Get login user information
**/user/get_user_info.do**


> request

```
No parameters
```
> response

success
```
{
    "status": 0,
    "data": {
        "id": 12,
        "username": "aaa",
        "email": "aaa@163.com",
        "phone": null,
        "role": 0,
        "createTime": 1479048325000,
        "updateTime": 1479048325000
    }
}
```

fail
```
{
    "status": 1,
    "msg": "The user is not logged in and cannot obtain current user information."
}

```


------

#### 5. Forgot password
**/user/forget_get_question.do**

localhost:8080/user/forget_get_question.do?username=geely



> request

```
username
```
> response

success

```
{
    "status": 0,
    "data": "Here is the problem"
}
```

fail
```
{
    "status": 1,
    "msg": "The user has not set a password recovery question"
}
```


---------

#### 6. Submit a question answer
**/user/forget_check_answer.do**

localhost:8080/user/forget_check_answer.do?username=aaa&question=aa&answer=sss


> request

```
username,question,answer
```

> response

There is a token in the correct return value, which is needed to change the password. Pass to the next interface



success

```
{
    "status": 0,
    "data": "531ef4b4-9663-4e6d-9a20-fb56367446a5"
}
```

fail

```
{
    "status": 1,
    "msg": "Wrong answer"
}
```


------

#### 7.Forgot password and reset password
**/user/forget_reset_password.do**

localhost:8080/user/forget_reset_password.do?username=aaa&passwordNew=xxx&forgetToken=531ef4b4-9663-4e6d-9a20-fb56367446a5

> request

```
username,passwordNew,forgetToken
```

> response

success

```
{
    "status": 0,
    "msg": "password has been updated"
}
```

fail
```
{
    "status": 1,
    "msg": "Change password operation is invalid"
}
```
or
```
{
    "status": 1,
    "msg": "Token has expired"
}
```


------
#### 8. reset password in Login status 
**/user/reset_password.do**

> request

```
passwordOld,passwordNew

```

> response

success

```
{
    "status": 0,
    "msg": "password has been updated"
}
```

fail
```
{
    "status": 1,
    "msg": "wrong old password"
}
```

------
#### 9. Update personal information in login status
**/user/update_information.do**

> request

```
email,phone,question,answer
```

> response

success

```
{
    "status": 0,
    "msg": "Update personal information successfully"
}
```

fail
```
{
    "status": 1,
    "msg": "User not logged in"
}
```


------
#### 10. Get the details of the currently logged in user and force login
**/user/get_information.do**


> request

```
No parameters
```
> response

success
```
{
    "status": 0,
    "data": {
        "id": 1,
        "username": "admin",
        "password": "",
        "email": "admin@163.com",
        "phone": "13800138000",
        "question": "question",
        "answer": "answer",
        "role": 1,
        "createTime": 1478422605000,
        "updateTime": 1491305256000
    }
}
```

fail
```
{
    "status": 10,
    "msg": "The user is not logged in. The current user information cannot be obtained. status=10, mandatory login."
}

```


------


#### 11. logout
**/user/logout.do**

> request

```
No parameter
```

> response

success

```
{
    "status": 0,
    "msg": "logout successfully"
}
```

fail
```
{
    "status": 1,
    "msg": "Server exception"
}
```


------



#### Template

**/user/.do**

> request

```
k
```

> response

success

```
k
```

fail
```
k
```

