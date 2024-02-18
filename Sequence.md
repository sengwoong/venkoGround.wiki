# 유저
## 유저검색
```mermaid
sequenceDiagram

    클라이언트->>클럭: currentUser()
    클럭->>클라이언트: self (현재 사용자 정보)
    alt self가 null이거나 유저네임이 없는 경우
        클라이언트->>클라이언트: Unauthorized 에러 발생
    else
        클라이언트->>데이터베이스: db.user.findUnique({ where: { externalUserId: self.id } })
        데이터베이스->>사용자API: externalUserId를 이용하여 사용자 정보 가져오기
        alt 사용자가 없는 경우
            데이터베이스->>클라이언트: NotFound 에러 발생
        else
            데이터베이스->>클라이언트: 사용자 정보
        end
    end
```
## 닉네임 기반 유저검색
```mermaid
sequenceDiagram
    클라이언트->>클럭: currentUser()
    클럭->>클라이언트: self (현재 사용자 정보)
    alt self가 null이거나 유저네임이 없는 경우
        클라이언트->>클라이언트: Unauthorized 에러 발생
    else
        클라이언트->>데이터베이스: db.user.findUnique({ where: { username } })
        데이터베이스->>사용자API: username을 이용하여 사용자 정보 가져오기
        alt 사용자가 없는 경우
            데이터베이스->>클라이언트: UserNotFound 에러 발생
        else self.username ≠ user.username
            데이터베이스->>클라이언트: Unauthorized 에러 발생
        else
            데이터베이스->>클라이언트: 사용자 정보
        end
    end


```

# 블록

## isBlockedByUser
```mermaid
sequenceDiagram
    participant 클라이언트
    participant getSelf
    participant 데이터베이스

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 사용자 정보 조회
    데이터베이스-->>getSelf: 사용자 정보 반환
    alt 사용자 정보가 없는 경우
        getSelf-->>클라이언트: User not found 에러 반환
    else
        클라이언트->>데이터베이스: 사용자 블록 정보 조회
        데이터베이스-->>클라이언트: 블록 정보 반환
        클라이언트->>클라이언트: 블록 정보에 따라 결과 반환
    end
```



## blockUser
```mermaid
sequenceDiagram
    participant 클라이언트
    participant getSelf
    participant 데이터베이스

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 사용자 정보 조회
    데이터베이스-->>getSelf: 사용자 정보 반환
    클라이언트->>데이터베이스: 사용자 블록 정보 생성
    데이터베이스-->>클라이언트: 생성된 블록 정보 반환
```


## unblockUser
```mermaid
sequenceDiagram

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 사용자 정보 조회
    데이터베이스-->>getSelf: 사용자 정보 반환
    클라이언트->>데이터베이스: 사용자 블록 정보 삭제
    데이터베이스-->>클라이언트: 삭제된 블록 정보 반환


```


## getBlockedUsers
```mermaid
sequenceDiagram

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 사용자 정보 조회
    데이터베이스-->>getSelf: 사용자 정보 반환
    클라이언트->>데이터베이스: 차단된 사용자 목록 조회
    데이터베이스-->>클라이언트: 차단된 사용자 목록 반환


```

# 보드

## getBoardsOfUserGroups 

```mermaid
sequenceDiagram

    participant 클라이언트
    participant 데이터베이스

    클라이언트->>데이터베이스: 사용자가 속한 그룹의 보드 리스트 조회
    데이터베이스-->>클라이언트: 사용자가 속한 그룹의 보드 리스트 반환
```

## getBoardsLeaderByUser

```mermaid
sequenceDiagram

    participant 클라이언트
    participant 데이터베이스

    클라이언트->>데이터베이스: 사용자가 리더인 보드 리스트 조회
    데이터베이스-->>클라이언트: 사용자가 리더인 보드 리스트 반환
```




## getAllBoardsWithSearch

```mermaid
sequenceDiagram

    클라이언트->>데이터베이스: 검색어를 포함하는 모든 보드 조회
    데이터베이스-->>클라이언트: 검색어를 포함하는 모든 보드 리스트 반환
```

## deleteBoard 
```mermaid
sequenceDiagram

    클라이언트->>데이터베이스: 보드 삭제 요청
    데이터베이스-->>클라이언트: 보드 삭제 결과 반환
```

## addBoardToGroup
```mermaid
sequenceDiagram

    클라이언트->>데이터베이스: 그룹에 보드 추가 요청
    데이터베이스-->>클라이언트: 보드 추가 결과 반환
```

## updateBoard
```mermaid
sequenceDiagram


    클라이언트->>데이터베이스: 보드 수정 요청
    데이터베이스-->>클라이언트: 보드 수정 결과 반환
```

## isBoardInUserGroup
```mermaid
sequenceDiagram


    클라이언트->>데이터베이스: 보드가 특정 유저의 그룹에 속해 있는지 확인 요청
    데이터베이스-->>클라이언트: 보드의 소속 그룹 확인 결과 반환
```

# 피드
## getStreams
```mermaid
sequenceDiagram

    클라이언트->>getSelf: getSelf() 호출
    alt 사용자가 존재하는 경우
        getSelf->>데이터베이스: 사용자 정보 조회
        데이터베이스-->>getSelf: 사용자 정보 반환
        클라이언트->>데이터베이스: 차단된 사용자 스트림 제외하고 스트림 조회
        데이터베이스-->>클라이언트: 사용자의 스트림 리스트 반환
    else 사용자가 존재하지 않는 경우
        클라이언트->>데이터베이스: 모든 스트림 조회
        데이터베이스-->>클라이언트: 모든 스트림 리스트 반환
    end
```