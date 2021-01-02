### API Document ❗️
---


| API | Routing |
| :-| :-----------|
| **auth** | /api/auth |
| **comment** | /api/comment |
| **lobby**    | /api/lobby |
| **mypage**    | /api/mypage |
| **post**    | /api/post |
| **utils**    | /api/utils |

--- 
### auth
| auth | URL | Method | URL Params | Data Params |Success Response | Error Response |
| :-|   :----| :------| :----------| :-----------|:----------------| :--------------|
| **login** | /api/auth/login  | post |   | object: <br/>```{ oAuth: int, email: string }``` | code:200 <br/> Content: <br/>```{ loginSuccess: true }``` | code:500 <br/> Content: <br/>```{ loginSuccess: false }``` |
| **logout** | /api/auth/logout  | get |   |  | code:200 <br/> Content: <br/>```{ logoutSuccess : true }``` | code:500 <br/> Content: <br/>```{ logoutSuccess: false }``` |
| **deleteuser** | /api/auth/deleteuser  | get |   |  | code:200 <br/> Content: ```{ deleteSuccess : true }``` | code:500 <br/> Content: <br/>```{ deleteSuccess: false }``` |
| **getuser** | /api/auth/getuser  | get |   |  | code:200 <br/> Content: <br/>```{ nickname : string, email: string, profileImg: string, introduction: string  }``` | code:500 <br/> Content: <br/>```{ getUserSeccess: false }``` |
| **updateuser** | /api/auth/updateuser  | post |   | object: <br/>```{ nickname: string, profileImg: string, likepost: string, introduction: string  }``` | code:200 <br/> Content: <br/>```{ updateSeccess: true }``` | code:500 <br/> Content: <br/>```{ updateSeccess: false }``` <br/> Content: <br/> ```{ updateSeccess: false, message: 'It is an existing nickname' }```|
| **isAuth** | /api/auth/isAuth  | get |  |  | code:200 <br/> Content: <br/> ```{ email : string, nickname : string, profileImg : string isAuth : true  }``` | code:500 <br/> Content:<br/> ```{ isAuth: false }``` |
--- 
### mypage
| mypage | URL | Method | URL Params | Data Params |Success Response | Error Response |
| :-|   :----| :------| :----------| :-----------|:----------------| :--------------|
| **getpost** | /auth/mypage/getpost/:userId  | get | ```userId=integer```  |  | code:200 <br/> Content: <br/>```{ getMyPost: true, post: [], userInfo: { nickname: string, profileImg: string, introduction: string } }``` or <br/>```{ message: 'no post' }``` | code:500 <br/> Content: <br/>```{ getMyPost: false }``` |
| **getlikepost** | /auth/mypage/getlikepost  | get |   |  | code:200 <br/> Content: <br/>```{ getlikepost: true, post: [] }``` or <br/>```{ message: 'no like post' }``` | code:500 <br/> Content: <br/>```{ getlikepost: false }``` |

--- 
### comment
| comment | URL | Method | URL Params | Data Params |Success Response | Error Response |
| :-|   :----| :------| :----------| :-----------|:----------------| :--------------|
| **write** | /api/comment/write  | post |   | object: <br/>```{ postId: int, comment: string, date: string }``` | code:200 <br/> Content: <br/>```{ writeComment : true }``` | code:500 <br/> Content: <br/>```{ writeComment : false, commentId : int }``` |
| **update** | /api/comment/update  | post |   | object: <br/>```{ postId: int, commentId: int, comment: string, date: string }``` | code:200 <br/> Content: <br/>```{ updateComment: true }``` | code:500 <br/> Content: <br/>```{ updateComment: false }```  <br/> code:400 <br/> Content: ```{ message: 'You are not the author of the comment' }``` |
| **delete** | /api/comment/delete  | post |   | object: <br/>```{ postId: int, commentId: int }``` | code:200 <br/> Content: <br/>```{ deleteComment: true }``` | code:500 <br/> Content: <br/>```{ deleteComment: false }```  <br/> code:400 <br/> Content: ```{ message: 'You are not the author of the comment' }``` |

---
### lobby
| lobby | URL | Method | URL Params | Data Params |Success Response | Error Response |
| :-|   :----| :------| :----------| :-----------|:----------------| :--------------|
| **filter** | /api/lobby/filter  | get | ```?acreage=int``` <br/> ```?housingType=int``` <br/> ```?space=int``` <br/> ```?color=int``` <br/> ```?sort=best``` <br/> ```?sort=recent```  |  | code:200 <br/> Content: <br/>```{ results: [] }``` | code:404 <br/> Content: <br/>```{ postLoad : false }``` |
| **getposts** | /api/lobby/getposts  | get |   |   | code:200 <br/> Content: <br/>```{ results : [] }``` | code:404 <br/> Content: <br/>```{ postLoad: false }```|
| **likepost** | /api/lobby/likepost  | post |   | object: <br/>```{ postId: int }``` | code:200 <br/> Content: <br/>```{ updateSuccess: true }``` | code:500 <br/> Content: <br/>```{ updateSuccess: false }```| 

---
### post
| lobby | URL | Method | URL Params | Data Params |Success Response | Error Response |
| :-|   :----| :------| :----------| :-----------|:----------------| :--------------|
| **write** | /api/post/write  | post |   | object: <br/>```{ acreage: int, housingType: int, space: int, color: int, description: string, roomImage: string, date : string }``` | code:200 <br/> Content: <br/>```{ posting: true, postId : int }``` | code:500 <br/> Content: <br/>```{ posting : false }``` |
| **read** | /api/post/read  | get |   | object: <br/>```{postId: int}```  | code:200 <br/> Content: <br/>```{ results : {} }``` | code:404 <br/> Content: <br/>```{ postRead: false }```|
| **update** | /api/post/update  | post |   | object: <br/>```{ postId: int, acreage: int, housingType: int, space: int, description: string, roomImage: string, color: int, date: string  }``` | code:200 <br/> Content: <br/>```{ postUpdate: true }``` | code:500 <br/> Content: <br/>```{ postUpdate: false }```| 
| **delete** | /api/post/delete  | post |   | object: <br/>```{ postId: int }``` | code:200 <br/> Content: <br/>```{ postDeleted: true }``` | code:500 <br/> Content: <br/>```{ postDeleted: false }```| 

---
### utils
| uploadimg | URL | Method | URL Params | Data Params |Success Response | Error Response |
| :-|   :----| :------| :----------| :-----------|:----------------| :--------------|
| **uploadimg** | /api/utils/uploadimg  | post |   | object: <br/> ``` { postId: 0 (OR) int, } ``` <br/> ```postId: 0 => 프로필이미지 업로드시``` <br/> ```postId: int => 게시판이미지 업로드시``` | code:200 <br/> Content: <br/> ```{ imageUrl: string }``` | code:500 <br/> Content: <br/>```{ uploadImg : false }``` |
| **deleteimg** | /api/utils/uploadimg/delete  | post |   | object: <br/> ```{ postId: 0 (OR) int, } ``` <br/> ```postId: 0 => 프로필이미지 삭제시``` <br/> ```postId: int => 게시판이미지 삭제시``` | code:200 <br/> Content: <br/> ```{ imageUrl: null }``` | code:500 <br/> Content: <br/> ```{ deleteImg : false }``` |