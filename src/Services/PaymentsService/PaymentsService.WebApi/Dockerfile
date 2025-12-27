# См. статью по ссылке https://aka.ms/customizecontainer, чтобы узнать как настроить контейнер отладки и как Visual Studio использует этот Dockerfile для создания образов для ускорения отладки.

# Этот этап используется при запуске из VS в быстром режиме (по умолчанию для конфигурации отладки)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080


# Этот этап используется для сборки проекта службы
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

COPY ["src/Common/Common.csproj", "Common/"]

COPY ["src/Services/PaymentsService/PaymentsService.WebApi/PaymentsService.WebApi.csproj", "src/Services/PaymentsService/PaymentsService.WebApi/"]
COPY ["src/Services/PaymentsService/PaymentsService.Application/PaymentsService.Application.csproj", "src/Services/PaymentsService/PaymentsService.Application/"]
COPY ["src/Services/PaymentsService/PaymentsService.Domain/PaymentsService.Domain.csproj", "src/Services/PaymentsService/PaymentsService.Domain/"]
COPY ["src/Services/PaymentsService/PaymentsService.Infrastructure/PaymentsService.Infrastructure.csproj", "src/Services/PaymentsService/PaymentsService.Infrastructure/"]
RUN dotnet restore "./src/Services/PaymentsService/PaymentsService.WebApi/PaymentsService.WebApi.csproj"
COPY . .
WORKDIR "/src/src/Services/PaymentsService/PaymentsService.WebApi"
RUN dotnet build "./PaymentsService.WebApi.csproj" -c $BUILD_CONFIGURATION -o /app/build

# Этот этап используется для публикации проекта службы, который будет скопирован на последний этап
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./PaymentsService.WebApi.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

# Этот этап используется в рабочей среде или при запуске из VS в обычном режиме (по умолчанию, когда конфигурация отладки не используется)
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "PaymentsService.WebApi.dll"]