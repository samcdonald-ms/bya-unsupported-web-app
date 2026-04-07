# bya-unsupported-web-app

Web application built with technologies that **Microsoft Azure does not support**.

## Unsupported Technologies

| Technology | Why Azure doesn't support it |
|---|---|
| **.NET Core 2.1** | End-of-life (August 2021). Azure App Service only supports current and LTS .NET releases. .NET Core 2.1 is no longer listed as a supported runtime stack in Azure. |
| **Amazon DynamoDB** | AWS-native NoSQL managed database service. Azure has no native integration or managed offering for DynamoDB; it is specific to the Amazon Web Services ecosystem. |

## Project Structure

```
src/
└── WebApp/                   # ASP.NET Core 2.1 MVC application
    ├── Controllers/
    │   ├── HomeController.cs
    │   └── ItemsController.cs
    ├── Models/
    │   └── Item.cs
    ├── Services/
    │   ├── IDynamoDbService.cs
    │   └── DynamoDbService.cs  ← Amazon DynamoDB v2 SDK
    ├── Views/
    │   ├── Home/Index.cshtml
    │   ├── Items/
    │   │   ├── Index.cshtml
    │   │   ├── Create.cshtml
    │   │   └── Delete.cshtml
    │   └── Shared/_Layout.cshtml
    ├── wwwroot/css/site.css
    ├── appsettings.json
    ├── Program.cs
    ├── Startup.cs
    └── WebApp.csproj           ← targets netcoreapp2.1
```

## Running Locally

### Prerequisites
- [.NET Core 2.1 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/2.1) (End-of-life; not available via Azure)
- An AWS account with a DynamoDB table named `Items` (partition key: `Id`, type String)
- AWS credentials configured (via `~/.aws/credentials` or environment variables)

### Steps

```bash
cd src/WebApp
dotnet restore
dotnet run
```

Navigate to `https://localhost:5001` to see the application.

### DynamoDB Table Setup

Create the table via AWS CLI:

```bash
aws dynamodb create-table \
  --table-name Items \
  --attribute-definitions AttributeName=Id,AttributeType=S \
  --key-schema AttributeName=Id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

## Why This Cannot Run on Azure

1. **Azure App Service** no longer lists .NET Core 2.1 as a supported runtime. Attempting to deploy will fail at the platform level.
2. **Amazon DynamoDB** is an AWS service. There is no Azure-hosted DynamoDB endpoint; all traffic must reach AWS infrastructure directly.

These two constraints together ensure this application cannot be hosted on Microsoft Azure.
