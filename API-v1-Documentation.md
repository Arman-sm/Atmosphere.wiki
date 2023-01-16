# API v1
**All paths are prefixed with `/api/v1/`**
| subjects |
| :------: |
| [audio](#Audio) |

# Audio
## `POST` audio/
It only accepts multipart forms. The audio has to be accessible with the name `audioFile`
It saves the audio sent to it.
You can also include `Title`, `Singer`, and `Format` and it will save them in the database too.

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

# User