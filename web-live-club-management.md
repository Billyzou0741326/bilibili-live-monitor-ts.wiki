# 目录
* [申请列表](#申请列表)
* [申请通过](#申请通过)
* [福利开启](#福利开启)
* [福利状态](#福利状态)


# 申请列表
[Top](#目录)

### Request

| name          | ps                                                                    |
|---------------|-----------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/activity/v1/UnionFans/getApplyList>    |
| host          | api.live.bilibili.com                                                 |
| path          | /activity/v1/UnionFans/getApplyList                                   |
| method        | GET                                                                   |


### Response

| key   | value |
|-------|-------|
| page  | 页数  |


### JSON返回值

```javascript
{
    "code": 0,
    "msg": "ok",
    "message": "ok",
    "data": {
        "totalPage": 1,
        "currentPage": 1,
        "totalApply": "1",
        "list": [
            {
                "apply_id": "8968605",
                "uid": "",
                "time": "2019-12-23 00:14:31",
                "uname": "",
                "uface": "https://i0.hdslb.com/bfs/face/73d6b00683ae16824166e8f1465db96dc6dcb8d0.jpg",
                "user_level": 28,
                "medal_level": 15,
                "medal_name": ""
            }
        ]
    }
}
```


# 申请通过
[Top](#目录)

### Request

| name          | ps                                                                |
|---------------|-------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/activity/v1/UnionFans/verify>      |
| host          | api.live.bilibili.com                                             |
| path          | /activity/v1/UnionFans/verify                                     |
| method        | POST                                                              |
| Content-Type  | application/x-www-form-urlencoded                                 |


### Data

| key           |
|---------------|
| apply_id      |
| status        |
| csrf_token    |
| csrf          |


### JSON返回值

```javascript
{
    "code": 0,
    "msg": "通过成功",
    "message": "通过成功",
    "data": []
}
```


# 福利开启
[Top](#目录)

### Request

| name          | ps                                                                        |
|---------------|-------------------------------------------------------------------        |
| url           | <http://api.live.bilibili.com/activity/v1/UnionFans/openPrivilege>        |
| host          | api.live.bilibili.com                                                     |
| path          | /activity/v1/UnionFans/openPrivilege                                      |
| method        | POST                                                                      |
| Content-Type  | application/x-www-form-urlencoded                                         |


### Data

| key           | value                         |
|---------------|-------------------------------|
| id            | 1 [,2] [,3] [,4] [,5] [,6]    |
| csrf_token    |                               |
| csrf          |                               |


### JSON Response

```javascript
{
    "code": 0,
    "msg": "开通成功",
    "message": "开通成功",
    "data": {
        "money_num": 78533054
    }
}
```


# 福利状态
[Top](#目录)

### Request

| name          | ps                                                                        |
|---------------|-------------------------------------------------------------------        |
| url           | <http://api.live.bilibili.com/activity/v1/UnionFans/getPrivilege>         |
| host          | api.live.bilibili.com                                                     |
| path          | /activity/v1/UnionFans/getPrivilege                                       |
| method        | GET                                                                       |


### JSON Response

```javascript
{
    "code": 0,
    "msg": "ok",
    "message": "ok",
    "data": {
        "money_num": "78457654",
        "list": {
            "1": 2,
            "2": 2,
            "3": 2,
            "4": 2,
            "5": 2,
            "6": 1
        }
    }
}
```
