## `GET` /invitations/{hash-code}

### Request

파라미터로 전달

### Response
```javascript
{
    templateBackgroundImageUrl:String,
    invitationTitle:String,
    invitationContents:String,
    invitationTime:LocalDateTime,
    invitationPlaceName:String,
    mapInfo:{
    ...
    },
    invitationImages:[
        {
            id:long
            imageUrl:string
        }:object, 
    ]:array,
}
```

## `POST` /invitations/invitation-images

### Request
이미지는 multipart upload를 통해 전송

## `PATCH` /invitations/invitation-images

### Request
이미지는 multipart upload를 통해 전송
#### Request body
```javascript
{
    id:long,
}
```

### Response

응답은 status code로 구분한다.

## `DELETE` /invitations/invitation-images

### Request body
```javascript
{
    id:long,
}
```

### Response

응답은 status code로 구분한다.