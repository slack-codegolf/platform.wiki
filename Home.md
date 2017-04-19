## Techs

- PaaS
  - [x] [heroku](https://dashboard.heroku.com/apps/slack-codegolf)
    - Tips: http://blog.mah-lab.com/2013/05/16/heroku-commons-16/
- Slack bot
  - [x] [node-slack-sdk](https://github.com/slackapi/node-slack-sdk)
    - Officially, no coffee-script, star=1200
  - [ ] [botkit](https://github.com/howdyai/botkit)
    - Thriving community, no coffee-script, star=6000
  - [ ] Hubot
    - Big community, with coffee-script, star=12000
- DB
  - [x] [redis](http://redis.shibu.jp/index.html)
    - by Redis Cloud in Heroku
    - [node_redis](https://github.com/NodeRedis/node_redis)
- Protocol
  - [x] [WebSocket](https://devcenter.heroku.com/articles/node-websockets)
    - don't need express(=http), but web process in Procfile need http connection: `Error R10 (Boot timeout) -> Web process failed to bind to $PORT within 60 seconds of launch`
    - Need to change the name: https://devcenter.heroku.com/articles/procfile#declaring-process-types
  - [ ] [SocketIO](https://devcenter.heroku.com/articles/node-websockets#option-2-socket-io)
- [free CI](http://thinca.hatenablog.com/entry/20150112/1421054945)
  - [x] Travis CI

## Redis

To use heroku, not speed but efficiency.

Firstly, 
- User score: to get the hash every question & language by `qLangScores = hgetall(`${userName}:s`)`
- Ranking: 
  - each User: `rankIndex = zcount(q + lang, 1, '(' + score)`
  - best5: `best5 = zrange(q + lang, 0, 4, 'WITHSCORES')`