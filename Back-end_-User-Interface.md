------ [MENU]
#### 1. The back-end administrator logs in
**/manage/user/login.do**
>request
```
String username,
String password
```
>response

success
```
{
  "status": 0,
  "data": {
    "id":12,
    "username":"aaa",
    "email":"aaa@163.com",
    "phone":null,
    "role":0,
    "createTime":1479048325000,
    "updateTime":1479048325000
  }
}
```
fail
```
{
  "status": 1,
  "msg":"wrong password"
  }
}
```

##### 2. List of users

**/manage/user/list.do**
>request
```
pageSize(default=30)
pageNum(default=1)
```
>response
success
```
{
  "status":0
  "data": {
    "pageNum":1,
    "pageSize":3,
    "size":3,
    "startRow":1,
    "endRow":3,
    "total":16,
    "pages":6,
    "list":[
      {
        "id":17,
        "username":"lily",
        "password":"123456"
        "email":"aaa@163.com",
        "phone":93927048,
        "role":0,
        "createTime":1479048325000,
        "updateTime":1479048325000
      },
      {
        "id":17,
        "username":"lily",
        "password":"123456"
        "email":"aaa@163.com",
        "phone":93927048,
        "role":0,
        "createTime":1479048325000,
        "updateTime":1479048325000
      }
    ],
    "firstPage":1,
    "prePage":0,
    "nextPage":2,
    "lastPage":6,
    "isFirstPage":true,
    "isLastPage":false,
    "hasPreviousPage":false,
    "hasNextPage":true,
    "navigatePages":8,
    "navigatepageNums": [
      1,
      2,
      3,
      4,
      5,
      6,
    ]
  }
}
```
fail
```
{
  "status":10,
  "msg":"The user is not logged in, please log in"
}
or
{
  "status":1,
  "msg":"Permission denied"
}

```