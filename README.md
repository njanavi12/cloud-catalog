
# Enterprise Cloud Service Catalog

This project is a Node.js web application developed using Express.js.

## Features
- Cloud Service Catalog webpage
- API for cloud services
- API for system status
- Responsive HTML interface

## Port Configuration

During local development, the application uses port 8080 as the default port. The server listens on localhost:8080, allowing developers to access and test the application through their browser. The code uses process.env.PORT || 8080, which means that if an environment port is provided, it takes priority over port 8080. In production, Vercel manages deployment and routing through its serverless platform. It does not require a traditional Express server to listen continuously on a fixed port. Instead, Vercel invokes the application through configured serverless functions and handles incoming requests automatically. This makes the application suitable for local testing and cloud deployment.