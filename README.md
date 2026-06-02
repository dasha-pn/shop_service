# Shop Service

Simple serverless application built with AWS Lambda and Serverless Framework.

## Technologies

- AWS Lambda
- Serverless Framework
- Node.js

## Endpoint

```http
GET /
```

### Response

```json
{
  "message": "Hello World!"
}
```

## Local Invocation

```bash
$ serverless invoke local --function hello
```

## Deployment

Deploy the service to AWS:

```bash
$ serverless deploy
```

## Project structure

```text
shop
├── handler.js
├── serverless.yml
├── package.json
└── README.md
```
