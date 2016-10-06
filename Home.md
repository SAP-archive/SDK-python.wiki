# Recast.AI - SDK Python

[logo]: https://github.com/RecastAI/SDK-Python/blob/master/misc/logo-inline.png "Recast.AI"

![alt text][logo]

Recast.AI official SDK in Python

## Synospis

This module is a wrapper around the [Recast.AI](https://recast.ai) API, and allows you to:
* [build a bot](https://github.com/RecastAI/SDK-Python/wiki/Build-your-bot)
* [analyze your text](https://github.com/RecastAI/SDK-Python/wiki/Analyse-text)

## Installation

```bash
pip install recastai
```

## Documentation

You can find the full documentation [here](https://github.com/RecastAI/SDK-Python/wiki).

## Specs

### Classes

This module contains 7 classes, as follows:

* [Client](https://github.com/RecastAI/SDK-Python/wiki/Class-Client) is the client allowing you to make requests.
* [Response](https://github.com/RecastAI/SDK-Python/wiki/Class-Response) wraps the response from a call to [Recast.AI](https://recast.ai) API with the text_request or file_request Client methods.
* [Conversation](https://github.com/RecastAI/SDK-Python/wiki/Class-Conversation) wraps the response from a call to [Recast.AI](https://recast.ai) API with the text_converse Client method.
* [Action](https://github.com/RecastAI/SDK-Python/wiki/Class-Action) represents an action to do when using the text_converse method.
* [Intent](https://github.com/RecastAI/SDK-Python/wiki/Class-Intent) represents an intent matched when using either the text_request, file_request or text_converse methods.
* [Entity](https://github.com/RecastAI/SDK-Python/wiki/Class-Entity) represents an entity extracted from an input.
* [RecastError](https://github.com/RecastAI/SDK-Python/wiki/Class-RecastError) is the error returned by the module.

Don't hesitate to dive into the code, it's commented ;)