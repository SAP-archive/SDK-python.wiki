You can use the [Recast.AI](https://recast.ai) API to bring your bot to life !

Once you have created your bot on the [platform](https://recast.ai) and built your conversation flow in the 'build' tab of your bot's page, you can use this SDK to make it interact with the world.

# Usage

Start by instantiating a [Client](https://github.com/RecastAI/SDK-Python/wiki/Class-Client) instance, as showed in [this page](https://github.com/RecastAI/SDK-Python/wiki/Class-Client).

```python
import recastai

client = recastai.Client(YOUR_TEXT, YOUR_LANGUAGE)
```

## Converse

You can then interact with it using the text\_converse method, as follows:

```python
response = client.text_converse(YOUR_TEXT)
reply = response.reply()

print(reply)

# Do your code
```

### Conversation Token

Each time you want to start a new conversation, just call text\_converse without the optional conversation\_token parameter.
In the response, you'll receive a new conversation\_token, corresponding to a fresh new conversation.

#### Note that you can also pass your own conversation\_token. It can be useful if you use a channel that already provides you unique conversation tokens.

```python
my_conversation_token = nil

response = client.text_converse('I live in Paris.')

# Get the conversation token
my_conversation_token = response.conversation_token

# Do your code
```

Then, you can pass it to the following text\_converse calls to continue the previously started conversation and benefit from the information already extracted.

```python
response = client.text_converse('What is the weather?', conversation_token=my_conversation_token)

# Get the location variable set at the previous call of text_converse
location = response.get_memory('location')

# Do your code
```

### Action

In the response you get from calling text\_converse, you can access [Action](https://github.com/RecastAI/SDK-Python/wiki/Class-Action) objects as follows:

```python
response = client.text_converse("What's the weather in Paris?")

# Get the action from the response
action = response.action

# Or the next actions
actions = response.next_actions

# If the action is done...
if action and action.done:
  # ...make a call to a weather API
```

An [Action](https://github.com/RecastAI/SDK-Python/wiki/Class-Action) is a wrapper around the intent detected, and contains, along with a slug and a reply, a boolean called 'done' that you can use to check if the current action is complete or not (if there's a missing knowledge for example).

### Memory management

Each conversation has an attribute - called 'memory' - used to store the knowledges extracted from the input it receives.
For example, if your user starts the conversation by telling his name, and you need it later in the conversation, you don't need to ask it him again, it will be stored in the 'memory' object.

The Conversation class provides a lot more attributes and methods - like static methods to help you manage the memory inside your conversations - documented [here](https://github.com/RecastAI/SDK-Python/wiki/Class-Conversation).

You can also start a conversation with a default memory by passing it as an optional parameter to text_converse

## Connect

Here is a list of our starter kits, to help you connect your bot to a channel:
* [Kik](https://github.com/RecastAI/bot-kik)
* [Slack](https://github.com/RecastAI/bot-slack)
* [Messenger](https://github.com/RecastAI/bot-messenger)
* [Microsoft Bot Connector](https://github.com/RecastAI/bot-microsoft-connector)

# More

For more information, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.

You can also look at the code as it is commented ;-)
