# HTTP Status Code Pack

A lightweight TypeScript package that provides commonly used HTTP status codes as simple, readable constants.

Use `HttpStatus.OK` instead of remembering numeric status codes like `200`.

## Installation

```bash
npm install http-status-code-pack
```

## Usage

### CommonJS

```javascript
const express = require("express");
const HttpStatus = require("http-status-code-pack");

const app = express();

app.get("/", (req, res) => {
  res.status(HttpStatus.OK).json({
    success: true,
    message: "Server is running",
  });
});

app.listen(5000, () => {
  console.log("Server is running on port 5000");
});
```

### ES Modules

```javascript
import express from "express";
import HttpStatus from "http-status-code-pack";

const app = express();

app.get("/", (req, res) => {
  res.status(HttpStatus.OK).json({
    success: true,
    message: "Server is running",
  });
});

app.listen(5000, () => {
  console.log("Server is running on port 5000");
});
```

**Response:**

```json
{
  "success": true,
  "message": "Server is running"
}
```

**HTTP Status:** `200 OK`

## Available HTTP Status Codes

### 1xx — Informational Responses

| Constant | Code | Description |
|---|---:|---|
| `CONTINUE` | 100 | The server is ready to receive the remaining request data. |
| `SWITCHING_PROTOCOLS` | 101 | The server is switching to another communication protocol. |
| `PROCESSING` | 102 | The server is still processing the request. |
| `EARLY_HINTS` | 103 | Provides early hints before the final response. |

### 2xx — Successful Responses

| Constant | Code | Description |
|---|---:|---|
| `OK` | 200 | The request was successful. |
| `CREATED` | 201 | A new resource was successfully created. |
| `ACCEPTED` | 202 | The request was accepted for processing. |
| `NON_AUTHORITATIVE_INFORMATION` | 203 | The response information was modified by a proxy. |
| `NO_CONTENT` | 204 | The request succeeded without returning a response body. |
| `RESET_CONTENT` | 205 | The client should reset the current document view. |
| `PARTIAL_CONTENT` | 206 | The server returned part of the requested resource. |

### 3xx — Redirection Responses

| Constant | Code | Description |
|---|---:|---|
| `MULTIPLE_CHOICES` | 300 | Multiple possible resources are available. |
| `MOVED_PERMANENTLY` | 301 | The resource has permanently moved to another URL. |
| `FOUND` | 302 | The resource is temporarily available at another URL. |
| `SEE_OTHER` | 303 | The client should retrieve another resource using GET. |
| `NOT_MODIFIED` | 304 | The resource has not changed since the previous request. |

### 4xx — Client Error Responses

| Constant | Code | Description |
|---|---:|---|
| `BAD_REQUEST` | 400 | The request contains invalid or incorrect data. |
| `UNAUTHORIZED` | 401 | Authentication is required or has failed. |
| `PAYMENT_REQUIRED` | 402 | Reserved for payment-related requirements. |
| `FORBIDDEN` | 403 | The client does not have permission to access the resource. |
| `NOT_FOUND` | 404 | The requested resource does not exist. |
| `METHOD_NOT_ALLOWED` | 405 | The requested HTTP method is not supported. |
| `NOT_ACCEPTABLE` | 406 | The server cannot provide an acceptable response format. |
| `REQUEST_TIMEOUT` | 408 | The server timed out waiting for the request. |
| `CONFLICT` | 409 | The request conflicts with the current resource state. |

### 5xx — Server Error Responses

| Constant | Code | Description |
|---|---:|---|
| `INTERNAL_SERVER_ERROR` | 500 | An unexpected server error occurred. |
| `NOT_IMPLEMENTED` | 501 | The server does not support the requested functionality. |
| `BAD_GATEWAY` | 502 | The server received an invalid response from an upstream server. |
| `SERVICE_UNAVAILABLE` | 503 | The server is temporarily unavailable. |
| `GATEWAY_TIMEOUT` | 504 | The upstream server did not respond in time. |

## TypeScript Support

All HTTP status code constants use `as const` to preserve their numeric literal types.

For example:

- `HttpStatus.OK` returns `200`.
- `HttpStatus.CREATED` returns `201`.
- `HttpStatus.NOT_FOUND` returns `404`.
- `HttpStatus.INTERNAL_SERVER_ERROR` returns `500`.

TypeScript automatically infers the exact numeric literal types, providing better type safety and autocomplete support.