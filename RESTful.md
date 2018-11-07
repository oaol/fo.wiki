# RESTful API

## url design

```
GET：读取（Read）
POST：新建（Create）
PUT：更新（Update）
PATCH：更新（Update），通常是部分更新
DELETE：删除（Delete）
```

### 动词 + 宾语 

> `GET /articles`


### 宾语必须是名词

> `error`:  
```
/getAllCars
/createNewCar
/deleteAllRedCars
```

### 使用复数

> `GET /articles/2`

## 状态码

```
1xx：相关信息
2xx：操作成功
3xx：重定向
4xx：客户端错误
5xx：服务器错误
```

### `API 不需要1xx状态码`

### 2xx

```
GET: 200 OK
POST: 201 Created
PUT: 200 OK
PATCH: 200 OK
DELETE: 204 No Content
```

### 3xx

API 用到的3xx状态码，主要是303 See Other，表示参考另一个 URL。

### 4xx

- 4xx状态码表示客户端错误，主要有下面几种。

- 400 Bad Request：服务器不理解客户端的请求，未做任何处理。

- 401 Unauthorized：用户未提供身份验证凭据，或者没有通过身份验证。

- 403 Forbidden：用户通过了身份验证，但是不具有访问资源所需的权限。

- 404 Not Found：所请求的资源不存在，或不可用。

- 405 Method Not Allowed：用户已经通过身份验证，但是所用的 HTTP 方法不在他的权限之内。

- 410 Gone：所请求的资源已从这个地址转移，不再可用。

- 415 Unsupported Media Type：客户端要求的返回格式不支持。比如，API 只能返回 JSON 格式，但是客户端要求返回 XML 格式。

- 422 Unprocessable Entity ：客户端上传的附件无法处理，导致请求失败。

- 429 Too Many Requests：客户端的请求次数超过限额。

### 5xx

API 不会向用户透露服务器的详细信息，所以只要两个状态码就够了。

- 500 Internal Server Error：客户端请求有效，服务器处理时发生了意外。

- 503 Service Unavailable：服务器无法处理请求，一般用于网站维护状态。

## response

### 返回 json

API 返回的数据格式，不应该是纯文本，而应该是一个 JSON 对象，因为这样才能返回标准的结构化数据。

HTTP 头的Content-Type属性要设为application/json。

### 发生错误时，不要返回 200 状态

`error`:

``` http

HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "failure",
  "data": {
    "error": "Expected at least two items in list."
  }
}

```

`ok`:  

``` http

HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "Invalid payoad.",
  "detail": {
     "surname": "This field is required."
  }
}

```


## 提供 API 链接


提供查询 api 的接口

例如，GitHub 的 API 都在 [api.github.com](Https://api.github.com) 这个域名。

## example

- login
    - POST /session