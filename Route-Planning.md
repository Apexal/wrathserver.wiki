## REST API

### POST `/characters`
Attempt to save a new character. If successful, returns the character code the server generated.

### GET `/characters/<character code>`
Attempt to fetch an existing character with that code. If marked as public, will successfully return the character data as JSON. If marked as private, will return a 404.

### PATCH `/characters/<character code>`
Attempt to mark a character as public for a time, given its secret access code in the request body.

---

## Websocket Server


### Pose Detection
Client message:
```js
{
  "type": "pose",
  "data": {
    "base64EncodedPoseImage": string,
    "base64EncodedImage": string,
    "desiredWidth": number,
    "desiredHeight": number
  }
}
```

Server response message:
```js
{
  "poseMatch": boolean,
  "base64EncodedImage": string // edited image with background removed, resized, moved, etc.
},
```

### Audio Cleanup
Client message:
```js
{
  "type": "audio",
  "data": {
    "base64EncodedAudio": string
  }
}
```

Server response message:
```js
{
  "base64EncodedAudio": string // edited audio, trimmed, noise reduced, etc.
},
```