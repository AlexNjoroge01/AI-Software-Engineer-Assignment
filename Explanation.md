Explanations

1.  What was the bug?
When making an API request, the code was supposed to check for three token states but in reality, it was only checking for two. It was supposed to check for
a) Null - This was refreshed and correctly handled.
b) A real OAuth2Token that has expired - This was refreshed and correctly handled.
c) A plain object {} - It was supposed to refresh but it did not. This is the broken case.

2. Why did it happen?
A plain object is truthy and so !this.oauth2Token evaluates to false and it's not an instanceof OAuth2Token which prevents the expiry check from running. Both conditions miss it, so the code just does nothing, no refresh, no Authorization header added.

3. Why does your fix actually solve it?
The fix adds a third condition: if the token is not a real OAuth2Token instance, refresh it. This directly covers the plain object case. The three conditions now map cleanly to the three bad states null, wrong type, and expired.

4. What's one realistic case your tests still don't cover?
A plain object with a future expiresAt and a real-looking accessToken. This could happen if a token was serialized to JSON and deserialized back. Therefore, you would get the right shape but lose the class instance. The current tests only use expiresAt: 0, so a "valid-looking" plain object is never tested.