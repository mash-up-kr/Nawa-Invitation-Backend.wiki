## `POST` /apis/v2/users

### Description

첫 화면 접속 시 유저 정보 저장 (일종의 로그인)

### Header
```
deviceIdentifier(기기 고유 번호): string
```

## `GET` /apis/v2/template-types

### Description

템플릿 유형을 알려주는 API

### Header
```
deviceIdentifier(기기 고유 번호): string
```

### Request

none

### Response

```
{
    invitationTypeItemList(초대장 유형 목록): [
        {
            templateId(초대장 유형 고유 번호): long,
            typeName(초대장 유형 이름): string,
            typeDescription(초대장 유형 설명): string,
            imageUrl(초대장 유형 이미지 주소): string,
            isExistInvitation(기존에 제작한 초대장 존재 여부): boolean,
            invitationHashCode(기존에 제작한 초대장 해시코드): String,
        }:,
        ...
    ]
}
```

## `POST` /apis/v2/invitations

### Description

초대장 등록 API

### Header

```
deviceIdentifier(기기 고유 번호): string
```

### Multipart upload

초대장에 포함할 이미지들을 multipart upload로 전송한다.  
이 때, 이미지들의 키값(name)은 files이다.  
예)  
![example](https://user-images.githubusercontent.com/47874101/94343876-40d7bd00-0056-11eb-8449-69a85816cc2b.png)


### Request Body

```
{
    templateId(초대장 유형 고유 번호): long,
    invitationTitle(초대장 제목): string,
    invitationContents(초대장 내용): string,
    invitationTime(초대장 시간): LocalDateTime,
    invitationAddressName(초대장 지번주소): string,
    invitationRoadAddressName(초대장 도로명 주소): string,
    invitationPlaceName(초대장 장소명): string,
    latitude(위도): double,
    longitude(경도): double,
}
```

### Response

```
{
    invitationHashCode(초대장 하위 경로): string
}
```

## `GET` /apis/v2/invitations/{hashcode}

### Description

초대장 정보 조회 API

### Header

```
deviceIdentifier(기기 고유 번호): string
```

### Request

none

### Response

```
{
    templateBackgroundImageUrl(배경이 포함된 초대장 유형 이미지 경로): string,
    templateTypeDescription(초대장 유형 설명): string,
    invitationTitle(초대장 제목): string,
    invitationContents(초대장 내용): string,
    invitationTime(초대장 시간): LocalDateTime,
    invitationPlaceName(초대장 장소명): string,
    mapInfo(지도 정보): {
        invitationAddressName(초대장 지번주소): string,
        invitationRoadAddressName(초대장 도로명 주소): string,
        latitude(위도): double,
        longitude(경도): double,
    },
    invitationImages(초대장에 등록된 이미지들): [
        {
            id(이미지 고유값): long,
            imageUrl(이미지 경로): string
        },
        ...
    ]
}
```

## `GET` /apis/v2/invitations/{hashcode}/comments

### Description

{hashcode}에 해당하는 초대장의 댓글들을 불러오는 API

### Response

```
{
    comments: [
        {
            id: 댓글고유값(Long)
            userName: 이름(String)
            createdAt: 작성시간(LocalDateTime)
            content: 내용(String)
        },...
    ]
}
```

## `POST` /apis/v2/invitations/{hashcode}/comments

### Description

{hashcode}에 대해당하는 초대장에 댓글을 추가하는 API

### Request

```
userName: 이름(String)
content: 내용(String)
```