## `GET` /invitations/{hash-code}

### Description

초대장 상세정보를 조회할 때 이미지 정보 또한 함께 내려주므로 해당 API 참고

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

### Description

이미지 등록 API

### Request
이미지는 multipart upload를 통해 전송
Request body에 templateId를 함께 전송
{
    templateId: Long
}

### Response

응답은 status code로 구분한다.

## `PATCH` /invitations/invitation-images

### Description

이미지 수정 API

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

### Description

이미지 삭제 API

### Request body
```javascript
{
    id:long,
}
```

### Response

응답은 status code로 구분한다.