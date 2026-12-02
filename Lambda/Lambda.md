
# Step 8: Database
```
Goal 1: Get your Lambda function talking to the database (challenge step 8)
  1. Set up a Python Lambda function using the AWS web console (don't worry
about using SAM yet).
[…]
  3. Figure out how to write the Python code in your Lambda function that will
save a value to the DynamoDB table. You'll just be testing your Lambda function
from the console at this point. You'll need to figure out IAM permissions
between the function and the table as well.
```

  Create Event Functions/Use a blueprint/Create a microservice that interacts
with a DDB table (python3.12).  
Function name: `cloudResumeChallenge`  
API Gateway trigger: Create a new API/REST API

This is the default event JSON.
<details>
  <summary>Default event JSON</summary>

  ```
  {
    "body": "eyJ0ZXN0IjoiYm9keSJ9",
    "resource": "/{proxy+}",
    "path": "/path/to/resource",
    "httpMethod": "POST",
    "isBase64Encoded": true,
    "queryStringParameters": {
      "foo": "bar"
    },
    "multiValueQueryStringParameters": {
      "foo": [
        "bar"
      ]
    },
    "pathParameters": {
      "proxy": "/path/to/resource"
    },
    "stageVariables": {
      "baz": "qux"
    },
    "headers": {
      "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
      "Accept-Encoding": "gzip, deflate, sdch",
      "Accept-Language": "en-US,en;q=0.8",
      "Cache-Control": "max-age=0",
      "CloudFront-Forwarded-Proto": "https",
      "CloudFront-Is-Desktop-Viewer": "true",
      "CloudFront-Is-Mobile-Viewer": "false",
      "CloudFront-Is-SmartTV-Viewer": "false",
      "CloudFront-Is-Tablet-Viewer": "false",
      "CloudFront-Viewer-Country": "US",
      "Host": "1234567890.execute-api.us-east-1.amazonaws.com",
      "Upgrade-Insecure-Requests": "1",
      "User-Agent": "Custom User Agent String",
      "Via": "1.1 08f323deadbeefa7af34d5feb414ce27.cloudfront.net (CloudFront)",
      "X-Amz-Cf-Id": "cDehVQoZnx43VYQb9j2-nvCh-9z396Uhbp027Y2JvkCPNLmGJHqlaA==",
      "X-Forwarded-For": "127.0.0.1, 127.0.0.2",
      "X-Forwarded-Port": "443",
      "X-Forwarded-Proto": "https"
    },
    "multiValueHeaders": {
      "Accept": [
        "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8"
      ],
      "Accept-Encoding": [
        "gzip, deflate, sdch"
      ],
      "Accept-Language": [
        "en-US,en;q=0.8"
      ],
      "Cache-Control": [
        "max-age=0"
      ],
      "CloudFront-Forwarded-Proto": [
        "https"
      ],
      "CloudFront-Is-Desktop-Viewer": [
        "true"
      ],
      "CloudFront-Is-Mobile-Viewer": [
        "false"
      ],
      "CloudFront-Is-SmartTV-Viewer": [
        "false"
      ],
      "CloudFront-Is-Tablet-Viewer": [
        "false"
      ],
      "CloudFront-Viewer-Country": [
        "US"
      ],
      "Host": [
        "0123456789.execute-api.us-east-1.amazonaws.com"
      ],
      "Upgrade-Insecure-Requests": [
        "1"
      ],
      "User-Agent": [
        "Custom User Agent String"
      ],
      "Via": [
        "1.1 08f323deadbeefa7af34d5feb414ce27.cloudfront.net (CloudFront)"
      ],
      "X-Amz-Cf-Id": [
        "cDehVQoZnx43VYQb9j2-nvCh-9z396Uhbp027Y2JvkCPNLmGJHqlaA=="
      ],
      "X-Forwarded-For": [
        "127.0.0.1, 127.0.0.2"
      ],
      "X-Forwarded-Port": [
        "443"
      ],
      "X-Forwarded-Proto": [
        "https"
      ]
    },
    "requestContext": {
      "accountId": "123456789012",
      "resourceId": "123456",
      "stage": "prod",
      "requestId": "c6af9ac6-7b61-11e6-9a41-93e8deadbeef",
      "requestTime": "09/Apr/2015:12:34:56 +0000",
      "requestTimeEpoch": 1428582896000,
      "identity": {
        "cognitoIdentityPoolId": null,
        "accountId": null,
        "cognitoIdentityId": null,
        "caller": null,
        "accessKey": null,
        "sourceIp": "127.0.0.1",
        "cognitoAuthenticationType": null,
        "cognitoAuthenticationProvider": null,
        "userArn": null,
        "userAgent": "Custom User Agent String",
        "user": null
      },
      "path": "/prod/path/to/resource",
      "resourcePath": "/{proxy+}",
      "httpMethod": "POST",
      "apiId": "1234567890",
      "protocol": "HTTP/1.1"
    }
  }
  ```
</details>
<br/>

Any test involving this JSON results in an error:

```
{
  "errorMessage": "Expecting value: line 1 column 1 (char 0)",
  "errorType": "JSONDecodeError",
  "requestId": "9998a4d4-b4e9-4cc6-924e-7772bb26252e",
  "stackTrace": [
    "  File \"/var/task/lambda_function.py\", line 39, in lambda_handler\n    payload = event['queryStringParameters'] if operation == 'GET' else json.loads(event['body'])\n",
    "  File \"/var/lang/lib/python3.12/json/__init__.py\", line 346, in loads\n    return _default_decoder.decode(s)\n",
    "  File \"/var/lang/lib/python3.12/json/decoder.py\", line 338, in decode\n    obj, end = self.raw_decode(s, idx=_w(s, 0).end())\n",
    "  File \"/var/lang/lib/python3.12/json/decoder.py\", line 356, in raw_decode\n    raise JSONDecodeError(\"Expecting value\", s, err.value) from None\n"
  ]
}
```

  because the current body (`eyJ0ZXN0IjoiYm9keSJ9`) is not a valid JSON, and
`json.loads( event[ 'body' ] )` fails:

```
payload = event['queryStringParameters'] if operation == 'GET' else json.loads(event['body'])
```

  For now, let's use GET instead of POST and see if we can access the
`cloudResumeChallengeTable` somehow. We can also make the request shorter,
since many of its fields aren't actually used.

```
{
  "body": "eyJ0ZXN0IjoiYm9keSJ9",
  "resource": "/{proxy+}",
  "path": "/path/to/resource",
  "httpMethod": "GET",
  "isBase64Encoded": true,
  "queryStringParameters": {
    "foo": "bar"
  }
}
```

The error becomes:

```
Loading function
START RequestId: 1273e1c3-0aa3-4605-8256-9de1d8cec6ae Version: $LATEST
[ERROR] ParamValidationError: Parameter validation failed:
Missing required parameter in input: "TableName"
Unknown parameter in input: "foo", must be one of: TableName, IndexName, AttributesToGet, Limit, Select, ScanFilter, ConditionalOperator, ExclusiveStartKey, ReturnConsumedCapacity, TotalSegments, Segment, ProjectionExpression, FilterExpression, ExpressionAttributeNames, ExpressionAttributeValues, ConsistentRead
Traceback (most recent call last):
  File "/var/task/lambda_function.py", line 40, in lambda_handler
    return respond(None, operations[operation](dynamo, payload))
  File "/var/task/lambda_function.py", line 32, in <lambda>
    'GET': lambda dynamo, x: dynamo.scan(**x),
  File "/var/lang/lib/python3.12/site-packages/botocore/client.py", line 606, in _api_call
    return self._make_api_call(operation_name, kwargs)
  File "/var/lang/lib/python3.12/site-packages/botocore/context.py", line 123, in wrapper
    return func(*args, **kwargs)
  File "/var/lang/lib/python3.12/site-packages/botocore/client.py", line 1051, in _make_api_call
    request_dict = self._convert_to_request_dict(
  File "/var/lang/lib/python3.12/site-packages/botocore/client.py", line 1118, in _convert_to_request_dict
    request_dict = self._serializer.serialize_to_request(
  File "/var/lang/lib/python3.12/site-packages/botocore/validate.py", line 424, in serialize_to_request
    raise ParamValidationError(report=report.generate_report())
END RequestId: 1273e1c3-0aa3-4605-8256-9de1d8cec6ae
REPORT RequestId: 1273e1c3-0aa3-4605-8256-9de1d8cec6ae	Duration: 5.46 ms	Billed Duration: 493 ms	Memory Size: 512 MB	Max Memory Used: 87 MB	Init Duration: 487.38 ms
```

Luckily it tells us how the `queryStringParameters` field should be structured.

```
{
  "body": "eyJ0ZXN0IjoiYm9keSJ9",
  "resource": "/{proxy+}",
  "path": "/path/to/resource",
  "httpMethod": "GET",
  "isBase64Encoded": true,
  "queryStringParameters": {
    "TableName": "cloudResumeChallengeTable"
  }
}
```

  That's it. Honestly, I thought we needed to change `path` as well, but
apparently we don't.

```
{
  "statusCode": "200",
  "body": "{\"Items\": [], \"Count\": 0, \"ScannedCount\": 0, \"ResponseMetadata\": {\"RequestId\": \"QFQH579IVBG81OMH9ON2TB98LFVV4KQNSO5AEMVJF66Q9ASUAAJG\", \"HTTPStatusCode\": 200, \"HTTPHeaders\": {\"server\": \"Server\", \"date\": \"Sun, 29 Nov 2026 16:04:04 GMT\", \"content-type\": \"application/x-amz-json-1.0\", \"content-length\": \"39\", \"connection\": \"keep-alive\", \"x-amzn-requestid\": \"QFQH579IVBG81OMH9ON2TB98LFVV4KQNSO5AEMVJF66Q9ASUAAJG\", \"x-amz-crc32\": \"3413411624\"}, \"RetryAttempts\": 0}}",
  "headers": {
    "Content-Type": "application/json"
  }
}
```

Just to make sure, let's add an item to the table.
Explore items: Select `cloudResumeChallengeTable`, then Create item on the
right. `ViewCount` with value of zero.

if we run the test again, we get:

```
{
  "statusCode": "200",
  "body": "{\"Items\": [{\"ViewCount\": {\"N\": \"0\"}}], \"Count\": 1, \"ScannedCount\": 1, \"ResponseMetadata\": {\"RequestId\": \"8MEO69560TR4UUQJ96GFHS27GRVV4KQNSO5AEMVJF66Q9ASUAAJG\", \"HTTPStatusCode\": 200, \"HTTPHeaders\": {\"server\": \"Server\", \"date\": \"Sun, 29 Nov 2026 16:07:35 GMT\", \"content-type\": \"application/x-amz-json-1.0\", \"content-length\": \"62\", \"connection\": \"keep-alive\", \"x-amzn-requestid\": \"8MEO69560TR4UUQJ96GFHS27GRVV4KQNSO5AEMVJF66Q9ASUAAJG\", \"x-amz-crc32\": \"1405331413\"}, \"RetryAttempts\": 0}}",
  "headers": {
    "Content-Type": "application/json"
  }
}
```

That is exactly what we were expecting.  
Now, instead of GET, we use PUT to update the only item in the table.

```
{
  "body": "eyJ0ZXN0IjoiYm9keSJ9",
  "resource": "/{proxy+}",
  "path": "/path/to/resource",
  "httpMethod": "PUT",
  "isBase64Encoded": true,
  "queryStringParameters": {
    "TableName": "cloudResumeChallengeTable"
  }
}
```

  We get the same error as with the POST method: it's not easy to tell how we
should change the `body` field to achieve our goal. The only thing we know is
that it needs to be a valid JSON, because we are passing it to the `json.loads`
method.

```
{
  "body": "{}",
  "resource": "/{proxy+}",
  "path": "/path/to/resource",
  "httpMethod": "PUT",
  "isBase64Encoded": true,
  "queryStringParameters": {
    "TableName": "cloudResumeChallengeTable"
  }
}
```

Now we get something a bit more useful.

```
{
  "errorMessage": "Parameter validation failed:\nMissing required parameter in input: \"TableName\"\nMissing required parameter in input: \"Key\"",
  "errorType": "ParamValidationError",
  "requestId": "3d72c9b1-3253-47e3-87e4-3837b186551a",
  "stackTrace": [
    "  File \"/var/task/lambda_function.py\", line 40, in lambda_handler\n    return respond(None, operations[operation](dynamo, payload))\n",
    "  File \"/var/task/lambda_function.py\", line 34, in <lambda>\n    'PUT': lambda dynamo, x: dynamo.update_item(**x),\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 606, in _api_call\n    return self._make_api_call(operation_name, kwargs)\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/context.py\", line 123, in wrapper\n    return func(*args, **kwargs)\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 1051, in _make_api_call\n    request_dict = self._convert_to_request_dict(\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 1118, in _convert_to_request_dict\n    request_dict = self._serializer.serialize_to_request(\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/validate.py\", line 424, in serialize_to_request\n    raise ParamValidationError(report=report.generate_report())\n"
  ]
}
```

  We need a table name, and the key of the item we intend to update. We also
need to specify the new value, but who knows where.

```
{
  "body": "{ \"TableName\": \"cloudResumeChallengeTable\", \"Key\": { \"ViewCount\": { \"N\": \"0\" } } }",
  "resource": "/{proxy+}",
  "path": "/path/to/resource",
  "httpMethod": "PUT",
  "isBase64Encoded": true,
  "queryStringParameters": {
    "TableName": "cloudResumeChallengeTable"
  }
}
```

I wonder how to use newlines inside `body`.
  More or less at this point I remembered seeing an API reference for DynamoDB:
https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_UpdateItem.html

```
{
  "body": "{ \"TableName\": \"cloudResumeChallengeTable\", \"Key\": { \"ViewCount\": { \"N\": \"0\" } }, \"UpdateExpression\": \"set ViewCount = :val1\", \"ExpressionAttributeValues\": { \":val1\": { \"N\": \"1\" } } }",
  "resource": "/{proxy+}",
  "path": "/path/to/resource",
  "httpMethod": "PUT",
  "isBase64Encoded": true,
  "queryStringParameters": {
    "TableName": "cloudResumeChallengeTable"
  }
}
```

Guess we can't update values that are part of the key.

```
{
  "errorMessage": "An error occurred (ValidationException) when calling the UpdateItem operation: One or more parameter values were invalid: Cannot update attribute ViewCount. This attribute is part of the key",
  "errorType": "ClientError",
  "requestId": "5d4292fc-2dd9-46d2-bbae-1bfc2adc5875",
  "stackTrace": [
    "  File \"/var/task/lambda_function.py\", line 40, in lambda_handler\n    return respond(None, operations[operation](dynamo, payload))\n",
    "  File \"/var/task/lambda_function.py\", line 34, in <lambda>\n    'PUT': lambda dynamo, x: dynamo.update_item(**x),\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 606, in _api_call\n    return self._make_api_call(operation_name, kwargs)\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/context.py\", line 123, in wrapper\n    return func(*args, **kwargs)\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 1094, in _make_api_call\n    raise error_class(parsed_response, operation_name)\n"
  ]
}
```

  Let's delete the only item in the table by selecting it, and then choosing
`Actions/Delete items`; we create a new item with the same key value (`0`) and
a new attribute, say `ActualViewCount` (`Add new attribute/Number`). After
editing the update expression, the event JSON successfully sets
`ActualViewCount` to `1`. The next issue is going to be increasing the value,
instead of setting it to a fixed number. I doubt DynamoDB's API exposes an
action to do it, meaning we'll have to either:
- store the view count somewhere in the front-end, increase it, and store it in
  the table; or
- make a request to the table, increase the value, send it back to the table.

  These options are actually the same: we always need to make a request to the
table in order to read `ViewCount`.
