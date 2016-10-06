An instance of the Intent class is instantiated either by the [Conversation](https://github.com/RecastAI/SDK-Python/wiki/Class-Conversation) or the [Response](https://github.com/RecastAI/SDK-Python/wiki/Class-Response) constructors.

# Attributes

Each of the following methods corresponds to a Intent attribute

| Attributes  | Description                                                   |
| ----------- |:--------------------------------------------------------------|
| slug        | String: the slug of the intent                                |
| confidence  | Float: the detection score between 0 and 1 excluded           |

```python
# With the text_converse method
response = client.text_converse(YOUR_TEXT)

# Get the first intent
intent = response.intent()

print(intent.slug)

# With the text_request method
response = client.text_request(YOUR_TEXT)

# Get the first intent
intent = response.intent()

print(intent.confidence)

# With the fileRequest method
response = client.file_request(YOUR_FILE)
 
# Get the last intent
intent = response.intents[-1]

print(intent.slug)
```