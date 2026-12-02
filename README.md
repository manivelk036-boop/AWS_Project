# AWS AgentCore Customer Support AI

An AI-powered customer support agent developed during the
Getting Started with Amazon Bedrock AgentCore workshop.

## Features

- AI-powered customer support
- Persistent conversational memory
- Product information and return policies
- Automated warranty checking
- Cognito authentication
- MCP Gateway integration
- Cedar-based refund governance
- Zero-code AgentCore Harness
- CloudWatch observability
- Date-aware web search
- Flask chatbot interface

## Technology Stack

- Python
- Amazon Bedrock AgentCore
- Amazon Nova
- Strands Agents SDK
- Amazon Cognito
- AWS Lambda
- Amazon CloudWatch
- Flask
- HTML, CSS and JavaScript

## Architecture

Customer Interface
  -> Cognito Authentication
  -> AgentCore Runtime
  -> AgentCore Gateway
  -> Cedar Policies
  -> Warranty, Refund and Web Search Tools

## Configuration

AWS resources and credentials must be configured separately.
Workshop deployment identifiers and secrets are not intended
to be included in this repository.

Frontend environment variables:

- AWS_REGION
- RUNTIME_ARN
- COGNITO_WEB_CLIENT_ID
- COGNITO_USERNAME
- COGNITO_PASSWORD

## Project Status

Workshop prototype. Some evaluation and verification
exercises remain incomplete.

## Acknowledgements

Based on the official AWS Getting Started with
Amazon Bedrock AgentCore workshop.
