An instance of the Action class is instantiated by the [Conversation](https://github.com/RecastAI/SDK-python/wiki/Class-Conversation) constructor.

# Attributes

Each of the following methods corresponds to a Action attribute

| Attributes  | Description                                                   |
| ----------- |:--------------------------------------------------------------|
| slug        | String: the slug of the action                                |
| done        | Boolean: whether or not the action is completed               |
| reply       | String: the action's configured reply                         |

```python
response = client.text_converse(YOUR_TEXT)

# Get the current action
action = response.action
# Or the next one
action = response.next_action()

print(action.reply)
```