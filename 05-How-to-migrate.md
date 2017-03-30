# How to migrate?

This new version contains quite a few changes, as it now integrates the [Bot Connector API](https://man.recast.ai). All the tools you need to create a bot, from connecting it to channels like Messenger or Slack to leverage the information contained in your user's input, are now one *pip install* away! 🤖

The SDK now reflects the architecture of [Recast.AI](https://recast.ai), with two different clients: *request* and *connect*.

## Request

This client contains everything previously available in the **recastai** SDK.

Before, you used to instantiate it like that:
```python
import recastai

client = recastai.Client('YOUR_TOKEN')
```

Now you have to do:
```python
from recastai import Request

client = Request('YOUR_TOKEN')
```

We have also changed the name of some methods, so they are more friendly and reflect best what they do:

| Before          | Now 🚀       |
| --------------- | ------------ |
| text\_request     | analyse\_text  |
| file\_request     | analyse\_file  |
| text\_converse    | converse\_text |
| - | converse\_file |

Check [here]() if you want more details on the **request** API, and [here]() if you're more interested in the **converse** API.

## Connect

This client is a wrapper around the [Bot Connector API](https://man.recast.ai).
It allows you to connect your bot to any channels you want, from Messenger to Slack or Kik.

Now you can do it like that:
```python
from recastai import Connect

bot = Connect('YOUR_TOKEN')
```
You can receive, handle and send back a message like this:
```python
from recastai import Connect
from flask import Flask, request, jsonify

connect = Connect('YOUR_TOKEN')

def bot(request):
  message = connect.parse_message(request)

  # Get the content of the message
  content = message.content

  # Get the type of the message (text, picture,...)
  type = message.type

  # Add a reply, and send it
  replies = [{type: 'text', content: 'Hello, world'}]

  connect.send_message(replies, message.conversation_id)

  return jsonify(status=200)

app = Flask(__name__)
@app.route('/', methods=['POST'])
def root():
  return bot(request)

app.run()
```

You can find more details on the functions and classes related to the **connect** API [here]().