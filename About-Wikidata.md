Wikidata is a structured knowledge base for storing information to be used by not just humans, but also by machines. Achieving structured data is mainly done by making use of Items, which consist of a label, a description, and any aliases.  Items have codes starting with letter Q and some numbers following it, for example, item Q42. The label for the item Q42 is Douglas Adams, the description for the item Q42 is "English writer and humorist". Then we have Statements. Statements give detailed information about the item, and they consist of properties and values. Just like items, properties have codes starting with letter P and some numbers following it, for example, P69 for "educated at". Properties you can assign can have values that can specify the content. 

|Item|Property|Value|
|----|--------|-----|
|Q42|P69|Q691283|
|Douglas Adams|educated at|St John's College|

Please see the below figure.

![alt text][logo]

[logo]: https://upload.wikimedia.org/wikipedia/commons/a/ae/Datamodel_in_Wikidata.svg "Wikidata datamodel"

# What is the MediaWiki Action API?

 MediaWiki Action API is a web service. The type is REST, which is a flexible and scalable protocol that typically uses HTTP requests.

## How to use it

You can request for data from client slide to the server over HTTP and get the response back in a standard format (typically JSON). A request consists of an endpoint and a set of parameters. There are two types of request that can be made: GET and POST. For a GET request, a parameter would contain a query string in the URL. For a POST request, format the parameters in JSON format.  

## Request format

All Wikimedia Wikis have endpoints in this format http://example.org/w/api.php. To operate on the MediaWiki main site or English Wikipedia, use the related endpoint. For example, the English Wikipedia is at https://www.wikipedia.org/w/api.php For testing new accounts or test edits to pages, use the test wiki endpoint https://test.wikipedia.org/w/api.php.

In the query string in the URL, add the action parameter. It tells the API which action to perform. The most popular action is query (the URL would contain action=query), which allows fetching data from a wiki. Following the action parameter, add another parameter to indicate which one of the three query module types you want to perform:

* prop: get properties of pages  
* list: get list of pages matching a certain criterion
* meta: get meta information about the wiki and user

Finally, include the format parameter, which tells the API in which format to get the results. The recommended format is JSON. The API has supported other output formats in the past, but they are not generally recommended.

### A simple query

Let’s take an example of a simple query to understand what a typical GET Request and Response would look like in the context of the Action API.

Let's search for a title in a wiki. We will use the search module documented on API:Search.

### GET Request
To search for page titles matching Craig Noone, the URL for the HTTP GET request would be:

`api.php?action=query&list=search&srsearch=Craig%20Noone&format=jsonfm`

Explanation of each part of the URL:

* `http://en.wikipedia.org/w/api.php` is the main endpoint. In this case it is English Wikipedia.
* `action=query` means fetch data from wiki.
* `list=search` means get list of pages matching a criteria.
* `srsearch=Craig%20Noone` indicates the page title to search for. The %20 indicates a space character in a URL.
* `format=jsonfm` indicates JSON output, which is the recommended output format.