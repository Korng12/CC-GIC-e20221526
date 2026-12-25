# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** CHANTHA Mengkong
- **Student ID:** e20221526
- **Learner Lab user name:** 632665601446
- **Date completed:** 25/12/2026

## 1. DynamoDB table

The `Fruits` table used `Name` as its partition key and `Color` as its sort key.

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

The table contained green and red apples and a yellow lemon.

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

`FruitsAPI` had `POST /fruit` and `GET /fruit/{name}` methods.

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

The screenshot shows the GET method request, including the `name` path parameter and the `color` query parameter marked as required. It does not show the mapping template itself.

![GET method request settings](images/04-get-mapping-template.png)

## 5. POST /fruit

The CloudShell output shows `add_fruit.py` returning an empty response followed by an item for green grapes.

![POST request output](images/05-post-request.png)

## 6. GET /fruit/{name}

The CloudShell output shows a successful response for a red apple with a sweet flavor, as well as earlier invalid security token errors.

![GET request output](images/06-get-request.png)

## 7. Stage and Invoke URL

The API was deployed to the `v1` stage. The invoke URL is visible in the screenshot; the API has since been deleted.

![Stage v1](images/07-stage.png)

## Scripts

The three scripts were run in CloudShell but are not present in this repository. Add the original `populate_table.py`, `get_fruit.py`, and `add_fruit.py` files here before submitting.

## Questions

### 1. Why does DynamoDB accept two items with the same `Name`?

The table has a composite primary key: `Name` is the partition key and `Color` is the sort key. The combination must be unique, so `Apple / Red` and `Apple / Green` are different items.

### 2. Why does the API's GET method send a POST request to DynamoDB?

The client uses GET to request a fruit from the API. API Gateway translates that request into DynamoDB's API protocol, which uses an HTTP POST containing the operation and its JSON parameters. The two HTTP methods apply to different parts of the request.

### 3. What does a mapping template do?

A mapping template transforms an incoming request into the JSON format expected by the backend. For the GET integration, the table name identifies `Fruits`, the `name` path parameter supplies the `Name` key, and the `color` query parameter supplies the `Color` key. DynamoDB string values use the `S` type marker. The provided screenshot shows the request parameters, but not the template, so its exact contents cannot be verified from it.

### 4. What happened without the `color` parameter?

The available screenshots do not show a request without `color`, so the observed response cannot be confirmed. Both key values are needed for a DynamoDB `GetItem` request. Although `color` is marked required in the screenshot, the request validator is set to `None`, so that setting alone does not establish that API Gateway rejected the request before integration.

### 5. What is one advantage and one limit of direct integration?

An advantage is that API Gateway can call DynamoDB without maintaining a server or Lambda function. A limit is that complex validation, transformations, or business logic are harder to implement using mapping templates alone.

## Problems and how I solved them

The CloudShell output shows several `UnrecognizedClientException` errors stating that the security token was invalid, followed by successful responses. The screenshots do not show what changed, so I cannot confirm the fix.

## AI note

I used an AI assistant to help draft this README and explain the composite key and API integration. The assistant checked the explanations and evidence against the screenshots in this folder; the mapping template and original scripts were not available for inspection.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
