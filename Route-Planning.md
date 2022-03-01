### POST `/characters`
Attempt to save a new character. If successful, returns the character code the server generated.

### GET `/characters/<character code>`
Attempt to fetch an existing character with that code. If marked as public, will successfully return the character data as JSON. If marked as private, will return a 404.