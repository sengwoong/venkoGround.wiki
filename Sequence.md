# 유저검색
```mermaid
sequenceDiagram
    participant 클라이언트
    participant "@clerk/nextjs" as 클럭
    participant "@/lib/db" as 데이터베이스
    participant 사용자API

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
# 닉네임 기반 유저검색
```mermaid
sequenceDiagram
    participant 클라이언트
    participant "@clerk/nextjs" as 클럭
    participant "@/lib/db" as 데이터베이스
    participant 사용자API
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