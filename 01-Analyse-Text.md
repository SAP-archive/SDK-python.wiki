                                                                                                                               
You can use the [SAP Conversational AI](http://cai.tools.sap) API to analyse your text or your audio file, and extract useful information from it.

You can jump at the end of this page if you're looking for more details on the **Response** returned by the calls to *analyse_text* and *analyse_file* methods.

## Usage

Start by instantiating either a **Client** or a **Request** object, as shown below:

```python
import sapcai

client = new sapcai.Client('YOUR_TOKEN')
request = client.request

# ...is the same as...

request = sapcai.Request('YOUR_TOKEN')
```

### Text analysis

Use the *analyse_text* method of the client, and after a call to our API, we return a **Response** object containing the enriched entities extracted from your text, the intents detected and some additional information.

*Please note that the length of the text is limited to 512 chars by call.*

```python
response = request.analyse_text('YOUR_TEXT')

# get the intent detected
intent = response.intent

# get all the location entities extracted from your text
locations = response.all('location')

# Do your code
```

### [DEPRECATED] Audio analysis

Use the *analyse_file* method of the client, and after a call to our API, we return you a **Response** object containing the enriched entities extracted from your speech, the intents detected and some other useful information.

*Please note that the length of the audio is limited to 10 seconds by call.*

```python
response = request.analyse_file('YOUR_FILE')

# get the intent detected
intent = response.intent

# get all the location entities extracted from your text
locations = response.all('location')

# Do your code
```

# Response

A Response is generated after a call to either *analyse_text* or *analyse_file* **Request** methods.

### Attributes

An instance of the Response class provides each of the following attributes:

| Attributes  | Type                                                |
| ----------- | :---------------------------------------------------|
| raw         | String: the raw unparsed json response              |
| uuid        | String: the uuid of the request                     |
| source      | String: the user input                              |
| intents     | Array[object]: all the matched intents              |
| act         | String: the act of the processed sentence           |
| type        | String: the type of the processed sentence          |
| sentiment   | String: the sentiment of the processed sentence     |
| entities    | Array[[Entity](https://github.com/SAPConversationalAI/SDK-NodeJS/wiki/Class-Entity)]: the array of entities                |
| language    | String: the language of the input                   |
| processing_language | String: the language used to process the input |
| version     | String: the version of the json                     |
| timestamp   | String: the timestamp at the end of the processing  |
| status      | String: the status of the response                  |

### Methods

#### Get the first detected intent

| Method        | Params | Return                            |
| ------------- |:------:| :-------------------------------- |
| intent        |        | Object: the first detected intent |

```python
response = request.analyse_text('YOUR_TEXT')

intent = response.intent

if (intent.slug === 'geetings' && intent.confidence > 0.7):
	# Do your code
```

#### Get one entity

| Method        | Params        | Return                            |
| ------------- |:-------------:| :-------------------------------- |
| get(name)     | name: String  | Entity: the first Entity matched  |

```python
response = request.analyse_text('YOUR_TEXT')

location = response.get('location')
```

#### Get all entities matching name

| Method        | Params        | Return                                   |
| ------------- |:-------------:| :--------------------------------------- |
| all(name)     | name: String  | Array[Entity]: all the Entities matched  |

```python
response = request.analyse_text('YOUR_TEXT')

locations = response.all('location')
```

#### Act helpers

| Method        | Params | Return                                       |
| ------------- |-------:| :--------------------------------------------|
| is\_assert    |        | Bool: whether or not the act is an assertion |
| is\_command   |        | Bool: whether or not the act is a command    |
| is\_wh\_query |        | Bool: whether or not the act is a question   |
| is\_yn\_query |        | Bool: whether or not the act is a query      |

#### Type helpers

| Method           | Params | Return                                                          |
| ---------------- |-------:| :---------------------------------------------------------------|
| is\_abbreviation |        | Bool: whether or not the sentence is asking for an abbreviation |
| is\_entity       |        | Bool: whether or not the sentence is asking for an entity       |
| is\_description  |        | Bool: whether or not the sentence is asking for a description   |
| is\_Human        |        | Bool: whether or not the sentence is asking for a human         |
| is\_location     |        | Bool: whether or not the sentence is asking for a location      |
| is\_number       |        | Bool: whether or not the sentence is asking for a number        |

#### Sentiment helpers

| Method        | Params | Return                                               |
| ------------- |-------:| :----------------------------------------------------|
| is\_vpositive |        | Bool: whether or not the sentiment is very positive  |
| is\_positive  |        | Bool: whether or not the sentiment is positive       |
| is\_neutral   |        | Bool: whether or not the sentiment is neutral        |
| is\_negative  |        | Bool: whether or not the sentiment is negative       |
| is\_vnegative |        | Bool: whether or not the sentiment is very negative  |


# More

For more information, do not hesitate to dive deeper in the code, as it is commented.