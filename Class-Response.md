# Instantiation

A Response is generated after a call to either text\_request or file\_request [Client](https://github.com/RecastAI/SDK-Python/wiki/Class-Client) methods.

# Attributes

An instance of the Response class provides each of the following attributes:

| Attributes  | Type                                                |
| ----------- | :---------------------------------------------------|
| raw         | String: the raw unparsed json response              |
| uuid        | String: the universal unique id of the request      |
| source      | String: the user input                              |
| intents     | Array[Intent]: all the matched intents              |
| act         | String: the act of the processed sentence           |
| type        | String: the type of the processed sentence          |
| sentiment   | String: the sentiment of the processed sentence     |
| entities    | Array[Entity]: the array of entities                |
| language    | String: the language of the input                   |
| version     | String: the version of the json                     |
| timestamp   | String: the timestamp at the end of the processing  |
| status      | String: the status of the response                  |

# Methods

## Get the first detected intent

| Method        | Params | Return                            |
| ------------- |:------:| :-------------------------------- |
| intent()      |        | Intent: the first detected intent |

```python
response = client.text_request(YOUR_TEXT)

intent = response.intent()

if intent.slug == 'greetings' and intent.confidence > 0.7:
  # Do your code
```

## Get one entity

| Method        | Params        | Return                            |
| ------------- |:-------------:| :-------------------------------- |
| get(name)     | name: String  | Entity: the first Entity matched  |

```python
response = client.text_request(YOUR_TEXT)

location = response.get('location')
```

## Get all entities matching name

| Method        | Params        | Return                                   |
| ------------- |:-------------:| :--------------------------------------- |
| all(name)     | name: String  | Array[Entity]: all the Entities matched  |

```python
response = client.text_request(YOUR_TEXT)

locations = response.all('location')
```

## Act helpers

| Method           | Params | Return                                       |
| ---------------- |-------:| :--------------------------------------------|
| is\_assert()     |        | Bool: whether or not the act is an assertion |
| is\_command()    |        | Bool: whether or not the act is a command    |
| is\_wh\_query()  |        | Bool: whether or not the act is a question   |
| is\_yn\_query()  |        | Bool: whether or not the act is a query      |

## Type helpers

| Method             | Params | Return                                                          |
| ------------------ |-------:| :---------------------------------------------------------------|
| is\_abbreviation() |        | Bool: whether or not the sentence is asking for an abbreviation |
| is\_entity()       |        | Bool: whether or not the sentence is asking for an entity       |
| is\_description()  |        | Bool: whether or not the sentence is asking for a description   |
| is\_human()        |        | Bool: whether or not the sentence is asking for a human         |
| is\_location()     |        | Bool: whether or not the sentence is asking for a location      |
| is\_number()       |        | Bool: whether or not the sentence is asking for a number        |

## Sentiment helpers

| Method          | Params | Return                                               |
| --------------- |-------:| :----------------------------------------------------|
| is\_vpositive() |        | Bool: whether or not the sentiment is very positive  |
| is\_positive()  |        | Bool: whether or not the sentiment is positive       |
| is\_neutral()   |        | Bool: whether or not the sentiment is neutral        |
| is\_negative()  |        | Bool: whether or not the sentiment is negative       |
| is\_negative()  |        | Bool: whether or not the sentiment is very negative  |