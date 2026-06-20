# Azure App Service samples

Demos that showcase **Azure App Service** (Web/API Apps) and **Notification Hubs**,
including a back-end API and cross-platform clients that consume it.

## What's included

| Folder | What it demonstrates |
| --- | --- |
| `API Apps/NewsApi` | An ASP.NET Core Web API that reads the [Windows Blog](https://blogs.windows.com) RSS feed and exposes the latest posts as a typed `FeedItem` list (`GET /api/news`). Designed to be published to Azure App Service. |
| `API Apps/NewsAPI.ClientAPI` | A generated/typed client for the News API used in the Codemotion 2016 demos. |
| `API Apps/SampleApiClient.Droid` | A Xamarin.Android client that consumes the API. |

## Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download)
- Visual Studio 2017+ (with the **ASP.NET** and, for the mobile client, **Xamarin** workloads)
- An Azure subscription to publish the API to App Service (optional for local runs)

## Getting started

1. Clone the repository.
2. Open `API Apps/NewsApi` and run it locally (`dotnet run`) — browse to `/api/news`.
3. To deploy, publish the project to an Azure App Service instance.
4. Point the clients at your API base URL.

## License

Released under the [MIT License](LICENSE).
