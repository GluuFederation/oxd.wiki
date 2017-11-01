![](https://trello-attachments.s3.amazonaws.com/57729c7ccb584ae79511ffd8/59ac38f0a2808a97c514af85/f1dc4c5bd574dd8c8f2301d39ea5af75/image.png)

## Version 1: 

1. The client requests access to a protected resource in your application. 

2. oxd connects the user to your preferred OpenID Connect Provider (OP) for authentication.

3. After authentication, oxd returns the user with claims to your app to make an access decision. 



## Version 2: 

1. A user requests access to a protected resource in your application. 

2. oxd connects the user to your preferred OpenID Connect Provider (OP) for authentication.

3. After authentication, oxd returns the user with claims to your app to make an enrollment and access decision. 