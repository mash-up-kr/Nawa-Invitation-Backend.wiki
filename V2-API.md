## `POST` /api/v2/users

### Description

첫 화면 접속 시 유저 정보 저장 (일종의 로그인)

### Header
```
deviceIdentifier(기기 고유 번호): string
```

## `GET` /api/v2/template-types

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
    invitationTypeItemList(템플릿 목록): [
        {
            templateId: long,
            typeName: string,
            typeDescription: string,
            imageUrl: string,
        }:,
        ...
    ]
}
```

## `POST` /api/v2/invitations

### Description

초대장 등록 API

### Header

```
deviceIdentifier(기기 고유 번호): string
```

### Request

```
{
    
}
```

### Response