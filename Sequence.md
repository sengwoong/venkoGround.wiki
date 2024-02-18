sequenceDiagram
```
mermaid
sequenceDiagram;
     Client->>+Clerk/Next.js: getSelf()
    Clerk/Next.js->>+Clerk/Next.js: currentUser()
    alt Authorized
        Clerk/Next.js-->>-Client: self
        Clerk/Next.js->>+Database: db.user.findUnique()
        Database-->>-Clerk/Next.js: user
        Clerk/Next.js-->>-Client: user
    else Unauthorized
        Clerk/Next.js--x Client: Error("Unauthorized")
```



    Client->>+Clerk/Next.js: getSelf()
    Clerk/Next.js->>+Clerk/Next.js: currentUser()
    alt Authorized
        Clerk/Next.js-->>-Client: self
        Clerk/Next.js->>+Database: db.user.findUnique()
        Database-->>-Clerk/Next.js: user
        Clerk/Next.js-->>-Client: user
    else Unauthorized
        Clerk/Next.js--x Client: Error("Unauthorized")
    end

    Client->>+Clerk/Next.js: getSelfByUsername(username)
    Clerk/Next.js->>+Clerk/Next.js: currentUser()
    alt Authorized
        Clerk/Next.js-->>-Client: self
        Clerk/Next.js->>+Database: db.user.findUnique()
        Database-->>-Clerk/Next.js: user
        Clerk/Next.js->>Clerk/Next.js: Check self.username
        alt Authorized
            Clerk/Next.js-->>-Client: user
        else Unauthorized
            Clerk/Next.js--x Client: Error("Unauthorized")
        end
    else Unauthorized
        Clerk/Next.js--x Client: Error("Unauthorized")
    end
