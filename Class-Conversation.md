# Instantiation

An instance of Conversation is generated after a call to the text\_converse client method.

If you need more information on how to use it, check [this page](https://github.com/RecastAI/SDK-Python/wiki/Build-your-bot).

# Attributes

An instance of the Conversation class provides each of the following attributes:

| Attributes          | Type                                                |
| ------------------- | :---------------------------------------------------|
| raw                 | String: the raw unparsed json response              |
| uuid                | String: the universal unique id of the api call     |
| source              | String: the user input                              |
| replies             | Array[String]: all the replies                      |
| action              | Action: the action of the response                  |
| next\_actions       | Array[Action]: the next actions of the conversation |
| memory              | Array[Entity]: the memory of the conversation       |
| entities            | Array[Entity]: the array of entities                |
| intents             | Array[Intent]: all the matched intents              |
| conversation\_token | String: the conversation token                      |
| language            | String: the language of the input                   |
| timestamp           | String: the timestamp at the end of the processing  |
| status              | String: the status of the response                  |

# Methods

## Get the first reply

| Method        | Params | Return                    |
| ------------- |:------:| :-------------------------|
| reply()       |        | String: the first reply   |

```python
response = client.text_converse(YOUR_TEXT)

reply = response.reply()
print(reply)
```

## Get the first next action

| Method         | Params | Return                        |
| -------------- |:------:| :---------------------------- |
| next\_action() |        | String: the first next action |

```python
response = client.text_converse(YOUR_TEXT)

action = response.next_action()
print(action.slug)
```

## Join all the replies

| Method            | Params         | Return                            |
| ----------------- |:--------------:| :---------------------------------|
| joined\_replies() | sep: String    | String: the replies concatenated  |

If there is no sep parameter provided, the replies will be joined with a space.

```python
response = client.text_converse(YOUR_TEXT)

reply_joined_by_space = response.joined_replies()
reply_joined_by_newline = response.joined_replies("\n")
```

## Get the memory

| Method           | Params         | Return                                          |
| ---------------- |:--------------:| :---------------------------------------------- |
| get\_memory()    | key: String    | Array[Entities]: the memory of the conversation |

If there is no key parameter provided, the entire memory is returned

```javascript
response = client.text_converse(YOUR_TEXT)

city = response.get_memory('city')

if city.value == 'Paris':
  # Do your code
```

# Class methods

The Conversation class provides three class methods

## Set the memory

set\_memory(token, conversation\_token, {key: {attribute: value}})

This method allows you to modify the memory of a conversation.
Please note that you can only set the value that has an existing key in the conversation on the platform.

```python
# Example to set a city object in the memory
Conversation.set_memory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN, {'city': {'value': 'Paris'}})

# Example to set an ingredient object in the memory
Conversation.set_memory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN, {
  'ingredient': {
    'value': 'asparagus',
    'type': 'vegetable',
    'season': 'spring',
  }
})
```

## Reset the memory

reset\_memory(token, conversation\_token, key=nil)

This method allows you to reset a specific field in the memory of a conversation.

```python
# Example to reset the city object in memory
Conversation.reset_memory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN, 'city')

# Example to reset the whole memory
Conversation.reset_memory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN)
```

## Reset the conversation

reset\_conversation(token, conversation\_token)

This method allows you to reset the entire conversation, from its memory to its action already done.

```python
# Reset the conversation
Conversation.reset_conversation(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN)
```