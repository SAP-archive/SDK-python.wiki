You can use the [Recast.AI](https://recast.ai) API to analyse your text or your audio file, and extract useful informations from it.

# Usage

Start by instantiating a [Client](https://github.com/RecastAI/SDK-Python/wiki/Class-Client) instance, as showed on [this page](https://github.com/RecastAI/SDK-Python/wiki/Class-Client).

```python
import recastai

client = recastai.Client(YOUR_TOKEN, YOUR_LANGUAGE)
```

## Text analyse

Use the text\_request method of the client, and after a call to our API, we will return to you a [Response](https://github.com/RecastAI/SDK-Python/wiki/Class-Response) object containing the enriched entities extracted from your text, the intents detected and some more useful information (a comprehensive list can be found [here](https://github.com/RecastAI/SDK-Python/wiki/Class-Response)).

Please note that the length of the text is limited to 256 chars by call.

```python
response = client.text_request(YOUR_TEXT)
intent = response.intent
locations = response.all('location')

# Do you code
```

## Audio analyse

Use the file\_request method of the client, and after a call to our API, we will return to you a [Response](https://github.com/RecastAI/SDK-Python/wiki/Class-Response) object containing the enriched entities extracted from your audio file, the intents detected and some more useful information (a comprehensive list can be found [here](https://github.com/RecastAI/SDK-Python/wiki/Class-Response)).

Please note that the length of the audio is limited to 10 seconds by call.

```python
response = client.file_request(YOUR_FILE)
intent = response.intent()
datetimes = response.all('datetime')

# Do your code
```

# More

For more information, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.
You can also look at the code as it is commented ;-)