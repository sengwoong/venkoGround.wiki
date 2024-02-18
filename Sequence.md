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


# 팔로우
## getFollowedUsers
```mermaid
sequenceDiagram

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 팔로우한 사용자들의 정보 조회
    데이터베이스-->>클라이언트: 팔로우한 사용자들의 정보 반환

```


## isFollowingUser
```mermaid
sequenceDiagram

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 특정 사용자를 팔로우 중인지 확인 요청
    데이터베이스-->>클라이언트: 팔로우 중인지 여부 반환


```

## followUser
```mermaid
sequenceDiagram

  
    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 특정 사용자를 팔로우 요청
    데이터베이스-->>클라이언트: 팔로우 결과 반환


```

## followUser
```mermaid
sequenceDiagram

    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 특정 사용자를 언팔로우 요청
    데이터베이스-->>클라이언트: 언팔로우 결과 반환
```

# 그룹

## createGroup
```mermaid
sequenceDiagram
  클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 새 그룹 생성 요청
    데이터베이스-->>클라이언트: 새 그룹 생성 결과 반환
```

## requestToJoinGroup
```mermaid
sequenceDiagram
클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 그룹 가입 요청 생성
    데이터베이스-->>클라이언트: 가입 요청 결과 반환
```



## inviteToGroup
```mermaid
sequenceDiagram
  클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 그룹 초대 메시지 생성
    데이터베이스-->>클라이언트: 초대 메시지 전송 결과 반환
```



## acceptGroupRequestAndAddUserToGroup
```mermaid
sequenceDiagram
     클라이언트->>데이터베이스: 그룹 가입 요청 수락 및 사용자 추가
    데이터베이스-->>클라이언트: 결과 메시지 반환
```



## viewAllGroups
```mermaid
sequenceDiagram
    클라이언트->>데이터베이스: 전체 그룹 조회 요청
    데이터베이스-->>클라이언트: 전체 그룹 조회 결과 반환
```





## viewMyGroups
```mermaid
sequenceDiagram
 클라이언트->>데이터베이스: 나의 그룹 조회 요청
    데이터베이스-->>클라이언트: 나의 그룹 조회 결과 반환
```




## removeUserFromGroup
```mermaid
sequenceDiagram
    클라이언트->>데이터베이스: 그룹에서 사용자 강퇴 요청
    데이터베이스-->>클라이언트: 강퇴 결과 메시지 반환
```


## leaveGroup
```mermaid
sequenceDiagram
    클라이언트->>데이터베이스: 그룹 탈퇴 요청
    데이터베이스-->>클라이언트: 탈퇴 결과 메시지 반환
```

## changeGroupLeader
```mermaid
sequenceDiagram
     클라이언트->>데이터베이스: 그룹 파티장 변경 요청
    데이터베이스-->>클라이언트: 파티장 변경 결과 메시지 반환
```


## deleteGroup
```mermaid
sequenceDiagram
    클라이언트->>데이터베이스: 그룹 삭제 요청
    데이터베이스-->>클라이언트: 삭제 결과 메시지 반환
```


## sendMessageToGroup
```mermaid
sequenceDiagram
    클라이언트->>데이터베이스: 그룹에 메시지 전송 요청
    데이터베이스-->>클라이언트: 전송 결과 메시지 반환
```

# 추천
## getRecommended

```mermaid
sequenceDiagram
    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 추천된 사용자 조회 요청
    데이터베이스-->>클라이언트: 추천된 사용자 목록 반환
```

# 검색
## getRecommended

```mermaid
 sequenceDiagram
    클라이언트->>getSelf: getSelf() 호출
    getSelf->>데이터베이스: 현재 사용자 정보 조회
    데이터베이스-->>getSelf: 현재 사용자 정보 반환
    클라이언트->>데이터베이스: 검색된 스트림 조회 요청
    데이터베이스-->>클라이언트: 검색된 스트림 목록 반환
```
#스트림
## getStreamByUserId
```mermaid
 sequenceDiagram
   participant 클라이언트
    participant 데이터베이스
```

#스트림
## getStreamByUserId
```mermaid
 sequenceDiagram
   participant 클라이언트
    participant 데이터베이스
```