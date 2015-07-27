# File Driver

## Options

- `path` : the path of the file
- `mode` : the file open mode. allowed in `append` or `create`. by default, this is `append`.

# Pusher Driver

## Options

- Pusher client credentials
  - URL Auth
    - `url` : like `PUSHER_URL`. format is `http://KEY:SECRET@api.pusherapp.com/apps/APP_ID`
  - Key Auth
    - `app_id` : Your pusher application ID.
    - `key` : Your pusher application key.
    - `secret` : Your pusher application secret.
- `channel` : the channel of a megahorn sending event target.
- `event` : the name of a megahorn sending event.

# Redis Driver

## Options

- `network` : the your redis network. by default, this is `tcp`.
- `address` : the your redis address. by default, this is `localhost:6379`
- `password` : the your redis password. by default, this is empty.
- `command` : the command of megahorn sending to redis. by default, this is `APPEND`. if you use megahorn to pub/sub, you should set `PUBLISH` to this.
- `key` : the key of megahorn sending to redis.

# Fluent Driver

## Options

- `host` : the your fluent host.
- `port` : the your fluent port.
- `timeout` : the timeout duration. written like `2s`, `1s500ms`.
- `prefix` : the prefix of tag.
- `tag` : the tag of megahorn sending event.