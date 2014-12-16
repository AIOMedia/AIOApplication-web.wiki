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

This the exhaustive list of built in sta

Response type                                             | Application status code | HTTP Status Code | Default message | when should you use it?
:-------------------------------------------------------- | :---------------------: | :--------------: | :-------------- | :----------------------
new Response.Default({*} [message])                       | 200                     | 200              | OK              |
new Response.Accepted({*} [message])                      | 202                     | 202              | Accepted        |
new Response.Data.Item({{}} data, {*} [message])          | 200                     | 200              | OK              |
new Response.Data.Collection({array} data, {*} [message]) | 200                     | 200              | OK              |
new Response.Data.NoResult({*} [message])                 | 200                     | 200              | No result       |
new Response.Data.NotFound({*} [message])                 | 404                     | 404              | Data Not found  |
new Response.Data.Created({{}} data, {*} [message])       | 201                     | 201              | Created         |
new Response.Data.Updated({{}} data, {*} [message])       | 200                     | 200              | Updated         |

### Response types



# User Interface