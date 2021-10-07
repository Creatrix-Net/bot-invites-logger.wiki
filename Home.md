# Hosting Guide

First in your `command prompt` run
```console
git clone https://github.com/The-4th-Hokage/bot-invites-logger.git
```

Then follow these steps:

```console
uvicorn minatoinvite.asgi:application --reload --lifespan off
```