# User Privacy and Data Security
* Our project uses [JWT](https://jwt.io/) (Json Web Tokens) for authentication and authorization. When user log in the system, they recieve a Bearer Token, the token is available for 24 hours. They need this token to authenticate themselves when they send requests to the server, if they don't provide it the system will stop them and provide auauthorized exception.

* this is how this is implemented:



![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/Screenshot%202024-04-02%20220204.png)