# User Privacy and Data Security
### Our project uses [JWT](https://jwt.io/) (Json Web Tokens) for authentication and authorization. When user log in the system, they recieve a Bearer Token, the token is available for 24 hours. They need this token to authenticate themselves when they send requests to the server, if they don't provide it the system will stop them and provide auauthorized exception.

 this is how it's implemented:

![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20220204.png)

1. When a user/client makes an HTTP request to the backend system which is running using spring boot container running on an Apache Tomcat embedded server, first thing that gets exceuted with the spring application is the JwtAuthFilter which is a once per request filter and has the role to validate and check everything regarding the JWT token that we have.


2. The internal filter in the JwtAuthFilter will check if we have the JWT token or not, if the token is missing , as we can see the server  will send 403 response :missing JWT.

3. If we have the JwtToken, the filter will extract the username subject or claim from the token and make a call using the UserDetailsService to try to fetch the user information from the database, then the response will be either user exists or not.

4. If the user is not fetched then the server will response 403, otherwise the validation process will start, because this token was generated for a specific user and now we want to validate this token based on the user 

5. The Validate JWT will call JwtService which will take the user itself and the token, if the token is invalid (expired or not for that user) then 403 response.

6. Otherwise we update the security context holder and set this connected user, we tell the rest of our filter chain that this user is now authintaced and we update the authenitcaton manager, then it will automatically dispatch the request and send it to DispatcherServlet which will send the request to the Controller which calls the corresponding service to do the required functionality of the request.


### For privacy, the password is signed and encrypted using HS256 algortith, so no one can decrypt it, this is our secuirty package:


 ![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20221233.png)

# Error Handling and Logging:

Our system handles exceptions and errors by using the @ExceptionHandler annotation, we defined 3 exceptions in our system which are

![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20224943.png)

We have 2 exception handlers, one for the Access Denied and one for the other excpetions