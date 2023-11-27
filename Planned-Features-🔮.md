- Onboarding, User Persona Creation
- "arukereso.hu" integration
- Shipping company integration (GLS / FoxPost)
- Sign Up confirmatio with 6 digit code instead of token button
- Add subscribed emails that receive certain specified updates (multiple emails for one account, useful e.g. for companies)
- Show progress bar on status message (visual "countdown" until it disappears)

Oauth Security Concerns
When handling OAuth2 tokens, such as those provided by Google for authentication and authorization, security is paramount. Here are some best practices for storing OAuth2 tokens, particularly for web applications:

Server-Side Storage:
Recommended Approach: Ideally, OAuth2 tokens should be stored on the server side within a secure, encrypted session store or database. This minimizes the risk of tokens being exposed to theft or interception.
When tokens need to be sent to the client, such as in a single-page application (SPA), they can be transmitted securely via HTTPS and then stored in memory, or as an HTTP-only secure cookie, which helps mitigate the risk of client-side JavaScript attacks like XSS.
Client-Side Storage (If Necessary):
If the tokens must be stored client-side, such as in a SPA where the server isn’t used to maintain session state, the localStorage and sessionStorage can be used, but with caution.
sessionStorage: This may be suitable for short-lived tokens, particularly those that are only needed for the duration of a session. However, it's still vulnerable to XSS attacks, as malicious scripts can access sessionStorage.
localStorage: This should generally be avoided for storing tokens because it persists across sessions and is also accessible via XSS attacks.
Cookies: Secure, HTTP-only cookies are a better option for storing tokens than localStorage or sessionStorage. They can't be accessed by JavaScript, reducing the risk of XSS attacks, and can be configured to be sent only over secure channels (using the Secure flag).
Use of Refresh Tokens:
If your application uses refresh tokens, storing these long-lived tokens requires even more caution. They should never be stored client-side. Always store refresh tokens on your server and issue short-lived access tokens to the client.
Token Handling:
Ensure that all token transmission occurs over secure channels (HTTPS).
Implement proper validation and sanitation on any input or output to mitigate XSS attacks.
Regularly rotate tokens to minimize the risk of old tokens being abused.
Security Headers and Policies:
Set HTTP security headers like Content-Security-Policy to restrict sources of executable scripts, which can prevent XSS attacks.
Implement additional security measures like Cross-Site Request Forgery (CSRF) tokens to protect against CSRF attacks.
Session Management:
Implement proper session management. Tokens should be tied to user sessions, and the sessions should expire after a reasonable period of inactivity.
Ensure that tokens are invalidated when the user logs out.
In summary, for the most secure handling of Google OAuth2 tokens, prefer server-side storage wherever possible, and if client-side storage is absolutely necessary, use secure, HTTP-only cookies. Always follow the latest security practices and guidelines provided by OAuth2 and the specific identity provider (in this case, Google).