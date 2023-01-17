# API v1
**All paths are prefixed with `/api/v1/`**
| subjects |
| :------: |
| [Audio](#audio) |
| [Token](#token) |
| [User](#user) |

# Audio
## `POST` audio/
It only accepts multipart forms. The audio has to be accessible with the name `audioFile`
It saves the audio sent to it.
You can also include `Title`, `Singer`, and `Format` and it will save them in the database too.

Supported formats are: 

'mp3', 'mpeg', 'opus', 'ogg', 'oga', 'wav', 'aac', 'caf', 'm4a', 'mp4','weba', 'webm', 'dolby', 'flac'

These are formats supported by howler.js, the player that the web interface uses.

### Examples
This form 
```html
<form action="/api/v1/audio" method="POST" enctype="multipart/form-data">
    <input type="text" name="Title"/>
    <input type="text" name="Singer"/>
    <input type="file" name="audioFile"/>
    <button type="submit">Submit</button>
</form>
```
Saves an audio on the server with a Title and a Singer.
The response **isn't going to contain anything** unless the query **`returnAudioID`** be a truthy value, either way the response code is going to be **201**

### Errors
| Response | Code | Reason |
| :------: | :--: | :----: |
| No Audio was Sent | 400 | |
| | 400 | Entering invalid information |

## `GET` audio/{AudioID}
In general, it returns information about the audio with the `AudioID` that you've entered.
You can mainly use it in two ways.

### 1. Send it with a `query` query for getting info about the audio.
| Query name | Is required | Default | Details |
| :------------: | :---------: | :-----: | :-----: |
| query | Yes |  | Possible options are `Title` `Singer` `Duration` `Format` |
#### Examples
```http
GET http://localhost/api/v1/audio/reSilieNT?query=Singer
```
Responds `Katy Perry`.

Of course, this is just an example and for getting info about an audio it has to be saved.
#### Errors
| Response | Code | Reason |
| :------: | :--: | :----: |
| Invalid Query | 400 | The thing that you've queried is not valid |
### 2. Send it without any queries or with the `start` query for streaming the audio.
#### Queries
| Query name | Is required | Default | Details |
| :--------: | :---------: | :-----: | :-----: |
| start | No | 0 | This value is in seconds |
#### Errors
| Response | Code |
| :------: | :--: |
| Start is more than audio's length | 400 |

## `PATCH` audio/{AudioID}
Modifies an audio's metadata. It accepts `JSON`.
### Examples
```http
PATCH http://localhost/api/v1/audio/REsiLienT
```
This is an example of the body of a valid request
```json
{
    "Title":"New Title",
    "Singer":"New Singer"
}
```
### Errors
| Response | Code |
| :------: | :--: |
| Audio ID Not Specified | 400 |
| Audio Format is Not Supported | 400 |
# Audios
## `GET` audios/
Sends you back a list of audios that you own.
### Examples
This is an example of the response
```json
[
    "ID",
    "Another ID",
    "Another ID"
]
```
# Token
This part is used to get a JWT from the server.

For using it you either have to set it as a bearer authorization cookie or send it as an Authorization header.

Note: If both are set then the Authorization header will be used.

### What does it contain?
The body of the JWT contains user's ID

You have to send a user's username and password as JSON in request's body.

Note: **Users' passwords are hashed** by **SHA1** and then stored on the database but passwords that are send for getting a token have to be in their base form though this might change soon.

The difference between `token/` and `token/cookie` is that `token/` sends you back a token while `token/cookie` sets an authorization cookie for you.

### Examples
The body of the request should look like this
```json
{
    "ID" : "username e.g. Arman",
    "password" : "password e.g. 9iM_2.RuB3bErTT (This is not hashed)"
}
```
### Errors
| Response | Code |
| :------: | :--: |
| User Not Found or Password is Incorrect | 400 |
## `POST` token/
## `POST` token/cookie
# User
## `POST` user/ or user/cookie
This part is used for user registration.
For more information about tokens see [this part](#token).

You have to send a user's username and password as JSON in request's body.

Note: **Users' passwords are hashed** by **SHA1** and then stored on the database but passwords that are send for getting a token have to be in their base form though this might change soon.

The difference between `register/` and `register/cookie` is that `register/` sends you back a token while `register/cookie` sets an authorization cookie for you.

### Examples
The body of the request should look like this
```json
{
    "ID" : "username e.g. Arman",
    "password" : "password e.g. 9iM_2.RuB3bErTT (This is not hashed)"
}
```
### Errors
| Response | Code |
| :------: | :--: |
| User Already Exists | 400 |
| Not Enough Info | 400 |

## `GET` user/id
This part sends you back your ID.
Thought the ID can be read from the JWT itself but it's just another way.