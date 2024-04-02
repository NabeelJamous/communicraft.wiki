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
### Error Handling:

Our system handles exceptions and errors by using the @ExceptionHandler annotation, we defined 3 exceptions in our system which are

![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20224943.png)

So whenever any of these excpeions occur, the system sends the correct response on Postman.
We have 2 exception handlers, one for the Access Denied and one for the other excpetions

### ExceptionsHandler:
``` Java
@ControllerAdvice
public class CustomExceptionHandler {
    @ExceptionHandler(AlreadyExistsException.class)
    public ResponseEntity<String> handleAlreadyExists(AlreadyExistsException e){
        return ResponseEntity.status(HttpStatus.CONFLICT).body(e.getMessage());
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<String> handleArguments(MethodArgumentNotValidException e){
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(e.getMessage());
    }

    @ExceptionHandler(LoginFailedException.class)
    public ResponseEntity<String> handleLoginFailedException(LoginFailedException e){
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(e.getMessage());
    }

   @ExceptionHandler(NotFoundException.class)
    public ResponseEntity<String> handleNotFoundException(NotFoundException e){
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(e.getMessage());
   }

   @ExceptionHandler(NoSuchElementException.class)
    public ResponseEntity<String> handleNoSuchElementException(NoSuchElementException e){
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(e.getMessage());
   }

   @ExceptionHandler(SQLIntegrityConstraintViolationException.class)
   public ResponseEntity<String> handleSQLIntegrityConstraintViolationException(SQLIntegrityConstraintViolationException e){
       return ResponseEntity.status(HttpStatus.NOT_FOUND).body(e.getMessage());
   }

} 

```
### AccessDeniedHandler

``` Java
@Component
public class CustomAccessDeniedHandler implements AccessDeniedHandler {

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response,
                       AccessDeniedException accessDeniedException) throws IOException {

        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.setContentType("application/json");
        String errorMessage = "Access denied. You are not authorized to access this resource.";

        ObjectMapper objectMapper = new ObjectMapper();
        String responseBody = objectMapper.writeValueAsString(errorMessage);

        PrintWriter writer = response.getWriter();
        writer.write(responseBody);
        writer.flush();
    }
}

```
### Logging:

We injected a LOGGER for each class, and added a LOGGER.INFO + LOGGER.ERROR to show some information on the console for the LOG file.

### Example:
``` Java
@PostMapping("/register")
    public ResponseEntity<String> register(@Valid @RequestBody RegisterDto registerDto) throws AlreadyExistsException {

        authService.register(registerDto);

        LOGGER.info("registering {}", registerDto.getUserName());
        return ResponseEntity.ok().body("User Created Successfully!");
    }
```


# Roles

As mentioned in the [User Profile](https://github.com/NabeelJamous/communicraft/wiki/Core-Features#user-profiles), there are three roles in our system : (ADMIN,CRAFTSMEN,BUYER), and each role has exclusive access:
* admins can add projects, assign leaders to projects, delete users, retrieve all users, add crafts.
* craftsmen can find projects with skill matching, join projects, all material services, and craftsmen leaders can create and assign tasks.
* buyers can find finished projects and buy them.

* We implemented this by using the @PreAuthorize annotation
Example:
``` Java
 @PreAuthorize("hasAuthority('CRAFTSMAN')")
```




# Email Service

We added an email service to our system, that sends an email in four cases:
1. When a craftsman joins a project, the leader recieves an email notification.
2. When a leader assigns a task to a team member, the team member recieves an email notification.
3. When a team member finishes a task, the leader recieves an email notification.
4. When a buyer buys a project, all admins recieve an email notification.

```Java
@Service
@RequiredArgsConstructor
/*
 * The EmailService class provides email-related services.
 */
public class EmailServiceImpl implements EmailService {
    private static final Logger LOGGER = LoggerFactory.getLogger(EmailServiceImpl.class);
    private final JavaMailSender mailSender;
    /**
     * Sends an email message.
     * This method sends an email message with the specified subject and body
     * It uses the configured mail sender to send the email. The email is sent from a fixed sender email address.
     *
     * @param toEmail the recipient email address
     * @param subject the subject of the email
     * @param body the body content of the email
     */
    @Override
    public void sendEmail(String toEmail, String subject, String body) {
        SimpleMailMessage message = new SimpleMailMessage();
        message.setFrom("communicraftt@gmail.com");
        message.setTo(toEmail);
        message.setText(body);
        message.setSubject(subject);
        mailSender.send(message);
        LOGGER.info("sending email..");
    }
}

```

### Example of the email:

![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20232251.png)



# External API's

We integrated an external api, called [ZenQuotes API](https://docs.zenquotes.io/zenquotes-documentation/) which has a bunch of different type of motivational quotes.
* These quotes are sent to team members when they recieve a task.

```Java
@Service
/*
 * The QuoteService class provides Quote-related services.
 */
public class QuoteServiceImpl implements ExternalAPIService {
    private static final String API_URL = "https://zenquotes.io/api/random/";
    public QuoteResponse getRandomQuote() {
        RestTemplate restTemplate = new RestTemplate();
        QuoteResponse[] quoteResponses = restTemplate.getForObject(API_URL, QuoteResponse[].class);
        if (quoteResponses != null && quoteResponses.length > 0) {
            return quoteResponses[0];
        } else {
            return null;
        }
    }
}
```

### Example: 

![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20232916.png)


# Summary
In conclusion, this project is for the community, we want to help enhance the craftsmanship in order to produce better products that benefits everyone.


# Future Work 
We might implement a task estimation service using NLP (Natural Language Processing) from OpenAI API.
