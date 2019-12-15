# Viewing the current mode

```bash
heroku config:get CFP_MODE
```

# Changing the current mode

```bash
heroku config:set CFP_MODE=<mode>
```

If `<mode>` is not one of known modes, it'll default to `cfp`.

# Description of modes

You can find a description of the capabilities in [mode.rb](https://github.com/UIKonf/cfp/blob/master/app/models/mode.rb).

### `inactive`

No log in, access only static pages.

### `cfp`

Users can log in, create and comment on proposals.

### `review`

Users can log in, update and comment on proposals. No new proposals can be created.

### `hold`

Users can log in and view proposals and comments.

### `selection`

Users can log in, view proposals and comments, and select their favourite proposals.

### `archive`

Users can log in, view proposals, comments, and their selections.