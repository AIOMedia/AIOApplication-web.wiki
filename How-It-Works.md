**What ?**

This section describes how AIOMedia has been built and which technologies/standards has been used.
You will also learn why the application has been designed this way, and if needed, the pros and cons this architecture.

**Who ?**

For **developers** who wants to :
* learn more about how it works internally.
* develop features for their instance of AIOMedia
* integrate AIOMedia to their existing Media/Home Improvement system
* replace some parts of the application by their own implementation (e.g. replace the server or the user interface)
* contribute to the core of AIOMedia

# Introduction

# Technologies

## What are the features we need

## How to do this ?

# Internationalization

**Why ?**


# Server API

## Response

The API implements a Response object which is returned to the client in **JSON format**.

A response MUST contain at least :
* a **status code**
* a **message**

It can also contains additional fields (depending on Response type), like data (e.g. a collection, a specific item) or metadata (e.g. pagination, number of results).
See [Response types](How-It-Works#response-types) for more information about what is contained in each Response type.

### Application status codes list

This is the exhaustive list of built in status.

Status       | Application status code | HTTP Status Code | Default message       | description
:----------- | :---------------------: | :--------------: | :-------------------- | :----------
OK           | 200                     | 200              | OK                    |
NO_RESULT    | 200                     | 200              | No result             |
UPDATED      | 200                     | 200              | Updated               |
CREATED      | 201                     | 201              | Created               |
ACCEPTED     | 202                     | 202              | Accepted              |
BAD_REQUEST  | 400                     | 400              | Bad Request           |
INVALID      | 400                     | 400              | Invalid Data          |
NOT_FOUND    | 404                     | 404              | Not found             |
UNAUTHORIZED | 401                     | 401              | Unauthorized          |
FORBIDDEN    | 403                     | 403              | Forbidden             |
SERVER_ERROR | 500                     | 500              | Internal Server Error |
UNAVAILABLE  | 503                     | 503              | Service Unavailable   |

### Response types

#### Default Responses

new Response.Default({*} [message])
new Response.Accepted({*} [message])

#### Data Responses

new Response.Data.Item({{}} data, {*} [message])
new Response.Data.Collection({array} data, {*} [message])
new Response.Data.NoResult({*} [message])
new Response.Data.NotFound({*} [message])
new Response.Data.Created({{}} data, {*} [message])
new Response.Data.Updated({{}} data, {*} [message])

#### Error Response



# User Interface