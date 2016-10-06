# Instantiation

A RecastError class is thrown when receiving an non-200 response from Recast.AI by the text\_converse, text\_request and file\_request [Client](https://github.com/RecastAI/SDK-Python/wiki/Class-Client) methods. This error can also be thrown by the class methods set\_memory, reset\_memory, and reset\_conversation of the [Conversation](https://github.com/RecastAI/SDK-Python/wiki/Class-Conversation) methods.

As it inherits from Exception, it implements the default exception methods.