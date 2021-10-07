This app implements the invite tracking and votes webhook of different botlists :)
#### List of supported `BotLists`
- [Top.gg](https://top.gg/)
- [VoidBots](https://voidbots.net/)
- [BladeList.gg](https://bladelist.gg/)
- [FatesList](https://fateslist.xyz)


First in your `command prompt` run
```console
git clone https://github.com/The-4th-Hokage/bot-invites-logger.git
```

Then follow these steps:

```console
uvicorn minatoinvite.asgi:application --reload --lifespan off
```