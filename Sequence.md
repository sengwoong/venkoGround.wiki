```mermaid
sequenceDiagram;
    participant Client
    participant "@clerk/nextjs" as Clerk
    participant "@/lib/db" as Database
    participant UserAPI

    Client->>Clerk: currentUser()
    Clerk->>Client: self (current user info)
    alt self is null or does not have username
        Client->>Client: throw Unauthorized Error
    else
        Client->>Database: db.user.findUnique({ where: { externalUserId: self.id } })
        Database->>UserAPI: Fetch user info by externalUserId
        alt user not found
            Database->>Client: throw NotFound Error
        else
            Database->>Client: user
        end
    end

    Client->>Clerk: currentUser()
    Clerk->>Client: self (current user info)
    alt self is null or does not have username
        Client->>Client: throw Unauthorized Error
    else
        Client->>Database: db.user.findUnique({ where: { username } })
        Database->>UserAPI: Fetch user info by username
        alt user not found
            Database->>Client: throw UserNotFound Error
        else self.username ≠ user.username
            Database->>Client: throw Unauthorized Error
        else
            Database->>Client: user
        end
    end

```

