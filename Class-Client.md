# Instantiation

The Client can be instantiated with a token and a language (both optional).

```python
client = new recastai.Client(YOUR_TOKEN, YOUR_LANGUAGE)
```

__Your tokens:__

[token]: https://github.com/RecastAI/SDK-Python/blob/master/misc/recast-ai-tokens.png "Tokens"

![alt text][token]

*Copy paste your request access token from your bot's settings.*

__Your language__
```python
client = new recastai.Client(YOUR_TOKEN, 'en')
```
*The language is a lowercase 639-1 isocode.*

# Attributes

An instance of the Client class provides each of the following attributes:

| Attributes    | Type                                                              |
| -----------   | :-----------------------------------------------------------------|
| token         | String: the request token from the Recast.AI platform             |
| language      | String: the default language used to make the requests to the API |

# Methods

## Text Converse

text\_converse(text, token=YOUR\_TOKEN, language=YOUR\_LANGUAGE, conversation\_token=YOUR\_CONVERSATION\_TOKEN, memory=YOUR\_MEMORY })

Please check [this page](https://github.com/RecastAI/SDK-Python/wiki/Build-your-bot) to get more information on how to use this method.

If you pass a token or a language in the options parameter, it will override your default client language or token.

```python
response = client.text_converse(YOUR_TEXT)

# Do your code
```

```python
# With optional parameters

response = client.text_converse(YOUR_TEXT, conversation_token=YOUR_CONVERSATION_TOKEN)

# Do your code
```

__If a language is provided:__ the language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used.

__If no language is provided:__ the language of the text is detected and is used for processing if your bot has expressions for it, else your bot's primary language is used for processing.

__If a conversation_token is provided:__ Please check [this page](https://github.com/RecastAI/SDK-Python/wiki/Build-your-bot) to get more information

## Text Request

text\_request(text, token=YOUR\_TOKEN, language=YOUR\_LANGUAGE)

If you pass a token or a language in the options parameter, it will override your default client language or token.

```python
response = client.text_request(YOUR_TEXT)

# Do your code
```

```python
# With optional parameters

response = client.text_request(YOUR_TOKEN, language=YOUR_LANGUAGE)

# Do your code
```

__If a language is provided:__ the language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used.

__If no language is provided:__ the language of the text is detected and is used for processing if your bot has expressions for it, else your bot's primary language is used for processing.


## File Request

file\_request(file, token=YOUR\_TOKEN, language=YOUR\_LANGUAGE)

If you pass a token or a language in the options parameter, it will override your default client language or token.

__file format: .wav__

```python
response = client.file_request(open(YOUR_FILE, 'rb'))

# Do your code
```

```python
# With optional parameters

response = client.file_request(open(YOUR_FILE, 'rb'), token=YOUR_TOKEN, language=YOUR_LANGUAGE)

# Do your code
```

__If a language is provided:__
Your bot's primary language is used for processing as we do not provide language detection for speech.

__If no language is provided:__
The language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used