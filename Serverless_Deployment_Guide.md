# Serverless Deployment Guide

## 🚀 Serverless Computing Overview

### What is Serverless?
Serverless computing allows you to build and run applications without managing servers. You pay only for the compute time you consume.

**Key Characteristics**:
- No server management
- Automatic scaling
- Pay-per-execution pricing
- Event-driven architecture
- Stateless functions

**Popular Serverless Platforms**:
- **AWS Lambda**
- **Azure Functions**
- **Google Cloud Functions**
- **Vercel/Netlify** (for frontend)

---

## ☁️ Azure Functions

### Azure Functions Basics

**Trigger Types**:
- HTTP Trigger
- Timer Trigger
- Queue Trigger
- Blob Trigger
- Event Grid Trigger
- Cosmos DB Trigger
- Service Bus Trigger

### HTTP Trigger Function (Node.js)

**function.json**:
```json
{
  "bindings": [
    {
      "authLevel": "function",
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": ["get", "post"]
    },
    {
      "type": "http",
      "direction": "out",
      "name": "res"
    }
  ]
}
```

**index.js**:
```javascript
module.exports = async function (context, req) {
    context.log('HTTP trigger function processed a request.');

    const name = req.query.name || (req.body && req.body.name);
    
    if (name) {
        context.res = {
            status: 200,
            body: {
                message: `Hello, ${name}!`,
                timestamp: new Date().toISOString()
            },
            headers: {
                'Content-Type': 'application/json'
            }
        };
    } else {
        context.res = {
            status: 400,
            body: {
                error: "Please pass a name in the query string or request body"
            }
        };
    }
};
```

### Timer Trigger Function

**function.json**:
```json
{
  "bindings": [
    {
      "name": "myTimer",
      "type": "timerTrigger",
      "direction": "in",
      "schedule": "0 */5 * * * *"
    }
  ]
}
```

**index.js**:
```javascript
module.exports = async function (context, myTimer) {
    const timeStamp = new Date().toISOString();
    
    if (myTimer.isPastDue) {
        context.log('Timer function is running late!');
    }
    
    context.log('Timer trigger function ran at:', timeStamp);
    
    // Perform scheduled task
    await performScheduledTask();
};

async function performScheduledTask() {
    // Your scheduled logic here
    console.log('Executing scheduled task...');
}
```

### Queue Trigger Function

**function.json**:
```json
{
  "bindings": [
    {
      "name": "myQueueItem",
      "type": "queueTrigger",
      "direction": "in",
      "queueName": "myqueue",
      "connection": "AzureWebJobsStorage"
    }
  ]
}
```

**index.js**:
```javascript
module.exports = async function (context, myQueueItem) {
    context.log('Queue trigger function processed:', myQueueItem);
    
    try {
        // Process queue message
        await processMessage(myQueueItem);
        context.log('Message processed successfully');
    } catch (error) {
        context.log.error('Error processing message:', error);
        throw error; // Message will be retried
    }
};

async function processMessage(message) {
    // Your processing logic
    console.log('Processing:', message);
}
```

### Blob Trigger Function

**function.json**:
```json
{
  "bindings": [
    {
      "name": "myBlob",
      "type": "blobTrigger",
      "direction": "in",
      "path": "uploads/{name}",
      "connection": "AzureWebJobsStorage"
    }
  ]
}
```

**index.js**:
```javascript
module.exports = async function (context, myBlob) {
    context.log("Blob trigger function processed blob \n Name:", context.bindingData.name, "\n Size:", myBlob.length, "Bytes");
    
    // Process the blob (e.g., image processing, file parsing)
    const result = await processBlob(myBlob, context.bindingData.name);
    
    context.log('Blob processed:', result);
};

async function processBlob(blobContent, fileName) {
    // Your blob processing logic
    return { fileName, processed: true };
}
```

### Azure Functions with Dependency Injection

**host.json**:
```json
{
  "version": "2.0",
  "logging": {
    "applicationInsights": {
      "samplingSettings": {
        "isEnabled": true,
        "maxTelemetryItemsPerSecond": 20
      }
    }
  },
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[3.*, 4.0.0)"
  }
}
```

**package.json**:
```json
{
  "name": "azure-functions-app",
  "version": "1.0.0",
  "scripts": {
    "start": "func start",
    "test": "jest"
  },
  "dependencies": {
    "@azure/functions": "^3.5.0",
    "axios": "^1.4.0"
  },
  "devDependencies": {
    "@azure/functions-core-tools": "^4.0.5"
  }
}
```

### Durable Functions (Orchestration)

**Orchestrator Function**:
```javascript
const df = require("durable-functions");

module.exports = df.orchestrator(function* (context) {
    const outputs = [];

    // Call activities in sequence
    outputs.push(yield context.df.callActivity("ActivityFunction1", "input1"));
    outputs.push(yield context.df.callActivity("ActivityFunction2", "input2"));
    
    // Call activities in parallel
    const parallelTasks = [];
    parallelTasks.push(context.df.callActivity("ActivityFunction3", "input3"));
    parallelTasks.push(context.df.callActivity("ActivityFunction4", "input4"));
    outputs.push(yield context.df.Task.all(parallelTasks));

    return outputs;
});
```

**Activity Function**:
```javascript
module.exports = async function (context) {
    const input = context.bindings.name;
    
    // Perform work
    const result = await performWork(input);
    
    return result;
};

async function performWork(input) {
    // Your activity logic
    return { processed: input, timestamp: new Date() };
}
```

### Deploy Azure Functions with Azure CLI

```bash
# Login to Azure
az login

# Create resource group
az group create --name myResourceGroup --location eastus

# Create storage account
az storage account create \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Standard_LRS

# Create function app
az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime node \
  --runtime-version 16 \
  --functions-version 4 \
  --name myfunctionapp \
  --storage-account mystorageaccount

# Deploy function app
func azure functionapp publish myfunctionapp

# View logs
az functionapp log tail --name myfunctionapp --resource-group myResourceGroup

# List functions
az functionapp function list --name myfunctionapp --resource-group myResourceGroup

# Get function URL
az functionapp function show \
  --name myfunctionapp \
  --resource-group myResourceGroup \
  --function-name HttpTrigger \
  --query invokeUrlTemplate
```

---

## 🔧 AWS Lambda

### Lambda Function (Node.js)

**Basic Handler**:
```javascript
exports.handler = async (event, context) => {
    console.log('Event:', JSON.stringify(event, null, 2));
    console.log('Context:', JSON.stringify(context, null, 2));
    
    const response = {
        statusCode: 200,
        headers: {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'
        },
        body: JSON.stringify({
            message: 'Hello from Lambda!',
            input: event
        })
    };
    
    return response;
};
```

### Lambda with API Gateway

```javascript
exports.handler = async (event) => {
    const { httpMethod, path, queryStringParameters, body } = event;
    
    console.log(`${httpMethod} ${path}`);
    
    try {
        switch (httpMethod) {
            case 'GET':
                return handleGet(queryStringParameters);
            case 'POST':
                return handlePost(JSON.parse(body));
            case 'PUT':
                return handlePut(JSON.parse(body));
            case 'DELETE':
                return handleDelete(queryStringParameters);
            default:
                return {
                    statusCode: 405,
                    body: JSON.stringify({ error: 'Method not allowed' })
                };
        }
    } catch (error) {
        console.error('Error:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: 'Internal server error' })
        };
    }
};

async function handleGet(params) {
    // GET logic
    return {
        statusCode: 200,
        body: JSON.stringify({ message: 'GET request', params })
    };
}

async function handlePost(data) {
    // POST logic
    return {
        statusCode: 201,
        body: JSON.stringify({ message: 'Created', data })
    };
}
```

### Lambda with DynamoDB

```javascript
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

const TABLE_NAME = process.env.TABLE_NAME;

exports.handler = async (event) => {
    const { httpMethod, pathParameters, body } = event;
    
    try {
        switch (httpMethod) {
            case 'GET':
                return await getItem(pathParameters.id);
            case 'POST':
                return await createItem(JSON.parse(body));
            case 'PUT':
                return await updateItem(pathParameters.id, JSON.parse(body));
            case 'DELETE':
                return await deleteItem(pathParameters.id);
        }
    } catch (error) {
        console.error(error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: error.message })
        };
    }
};

async function getItem(id) {
    const params = {
        TableName: TABLE_NAME,
        Key: { id }
    };
    
    const result = await dynamodb.get(params).promise();
    
    return {
        statusCode: 200,
        body: JSON.stringify(result.Item)
    };
}

async function createItem(item) {
    const params = {
        TableName: TABLE_NAME,
        Item: {
            id: Date.now().toString(),
            ...item,
            createdAt: new Date().toISOString()
        }
    };
    
    await dynamodb.put(params).promise();
    
    return {
        statusCode: 201,
        body: JSON.stringify(params.Item)
    };
}
```

### Lambda Layers

**Create Layer**:
```bash
# Create directory structure
mkdir -p nodejs/node_modules
cd nodejs
npm install axios moment

# Create layer zip
cd ..
zip -r layer.zip nodejs/

# Publish layer
aws lambda publish-layer-version \
  --layer-name my-dependencies \
  --zip-file fileb://layer.zip \
  --compatible-runtimes nodejs16.x
```

**Use Layer in Function**:
```bash
aws lambda update-function-configuration \
  --function-name my-function \
  --layers arn:aws:lambda:us-east-1:123456789012:layer:my-dependencies:1
```

### Serverless Framework

**serverless.yml**:
```yaml
service: my-serverless-app

provider:
  name: aws
  runtime: nodejs16.x
  region: us-east-1
  stage: ${opt:stage, 'dev'}
  environment:
    TABLE_NAME: ${self:service}-${self:provider.stage}-table
  iamRoleStatements:
    - Effect: Allow
      Action:
        - dynamodb:Query
        - dynamodb:Scan
        - dynamodb:GetItem
        - dynamodb:PutItem
        - dynamodb:UpdateItem
        - dynamodb:DeleteItem
      Resource: "arn:aws:dynamodb:${self:provider.region}:*:table/${self:provider.environment.TABLE_NAME}"

functions:
  api:
    handler: handler.main
    events:
      - http:
          path: /items
          method: get
          cors: true
      - http:
          path: /items
          method: post
          cors: true
      - http:
          path: /items/{id}
          method: get
          cors: true
      - http:
          path: /items/{id}
          method: put
          cors: true
      - http:
          path: /items/{id}
          method: delete
          cors: true
  
  scheduled:
    handler: scheduled.run
    events:
      - schedule: rate(5 minutes)
  
  processQueue:
    handler: queue.process
    events:
      - sqs:
          arn:
            Fn::GetAtt:
              - MyQueue
              - Arn
          batchSize: 10

resources:
  Resources:
    ItemsTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: ${self:provider.environment.TABLE_NAME}
        AttributeDefinitions:
          - AttributeName: id
            AttributeType: S
        KeySchema:
          - AttributeName: id
            KeyType: HASH
        BillingMode: PAY_PER_REQUEST
    
    MyQueue:
      Type: AWS::SQS::Queue
      Properties:
        QueueName: ${self:service}-${self:provider.stage}-queue

plugins:
  - serverless-offline
  - serverless-webpack

custom:
  webpack:
    webpackConfig: webpack.config.js
    includeModules: true
```

**Deploy with Serverless Framework**:
```bash
# Install Serverless Framework
npm install -g serverless

# Deploy to dev
serverless deploy

# Deploy to production
serverless deploy --stage production

# Deploy single function
serverless deploy function -f api

# Invoke function
serverless invoke -f api --data '{"key":"value"}'

# View logs
serverless logs -f api -t

# Remove deployment
serverless remove
```

---

## 🎯 Serverless Best Practices

### 1. Cold Start Optimization

```javascript
// Keep connections outside handler
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

// Reuse across invocations
let cachedData = null;

exports.handler = async (event) => {
    // Check cache first
    if (!cachedData) {
        cachedData = await fetchData();
    }
    
    // Use cached data
    return processData(cachedData, event);
};
```

### 2. Error Handling

```javascript
exports.handler = async (event) => {
    try {
        const result = await processEvent(event);
        
        return {
            statusCode: 200,
            body: JSON.stringify(result)
        };
    } catch (error) {
        console.error('Error processing event:', error);
        
        // Log to monitoring service
        await logError(error);
        
        return {
            statusCode: 500,
            body: JSON.stringify({
                error: 'Internal server error',
                requestId: event.requestContext?.requestId
            })
        };
    }
};
```

### 3. Environment Variables

```javascript
// Use environment variables for configuration
const config = {
    tableName: process.env.TABLE_NAME,
    apiKey: process.env.API_KEY,
    region: process.env.AWS_REGION,
    stage: process.env.STAGE || 'dev'
};

exports.handler = async (event) => {
    // Use config
    console.log(`Running in ${config.stage} environment`);
};
```

### 4. Structured Logging

```javascript
const logger = {
    info: (message, data = {}) => {
        console.log(JSON.stringify({
            level: 'INFO',
            message,
            timestamp: new Date().toISOString(),
            ...data
        }));
    },
    error: (message, error, data = {}) => {
        console.error(JSON.stringify({
            level: 'ERROR',
            message,
            error: error.message,
            stack: error.stack,
            timestamp: new Date().toISOString(),
            ...data
        }));
    }
};

exports.handler = async (event) => {
    logger.info('Function invoked', { eventType: event.type });
    
    try {
        const result = await processEvent(event);
        logger.info('Function completed', { result });
        return result;
    } catch (error) {
        logger.error('Function failed', error, { event });
        throw error;
    }
};
```

### 5. Timeout Management

```javascript
exports.handler = async (event, context) => {
    const timeoutBuffer = 1000; // 1 second buffer
    const deadline = context.getRemainingTimeInMillis() - timeoutBuffer;
    
    const timeoutPromise = new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Function timeout')), deadline);
    });
    
    try {
        const result = await Promise.race([
            processEvent(event),
            timeoutPromise
        ]);
        
        return result;
    } catch (error) {
        if (error.message === 'Function timeout') {
            // Handle timeout gracefully
            await saveProgress();
        }
        throw error;
    }
};
```

---

## 🎤 Serverless Interview Questions

**Q: What are the advantages of serverless computing?**
**A**:
- No server management
- Automatic scaling
- Pay only for execution time
- Built-in high availability
- Faster time to market
- Reduced operational costs

**Q: What are cold starts and how do you minimize them?**
**A**:
- Cold start: Delay when function is invoked after being idle
- Minimization strategies:
  - Keep functions warm with scheduled pings
  - Reduce package size
  - Use provisioned concurrency (AWS)
  - Minimize dependencies
  - Keep connections outside handler

**Q: How do you handle state in serverless applications?**
**A**:
- Use external storage (DynamoDB, S3, Redis)
- Use step functions for workflows
- Use durable functions for orchestration
- Cache data in memory (reused across invocations)
- Use queues for async processing

**Q: What are the limitations of serverless?**
**A**:
- Execution time limits (15 min AWS Lambda)
- Cold start latency
- Limited control over infrastructure
- Vendor lock-in
- Debugging challenges
- Stateless nature

**Q: How do you monitor serverless applications?**
**A**:
- CloudWatch/Application Insights for logs
- X-Ray/Application Insights for tracing
- Custom metrics
- Structured logging
- Third-party tools (Datadog, New Relic)

Good luck with your interview! 🚀
