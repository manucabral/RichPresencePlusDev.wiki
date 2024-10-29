
# Presence
Abstract class for creating a new presence.
## Attributes

- `name`: *str*

- `author`: *str*

- `web`: *boolean*

- `enabled`: *boolean*

- `running`: *boolean*

- `update_interval`: *int*

- `metadata_file`: *boolean*

- `dev_mode`: *boolean*

- `client_id`: *str*
  - The presence Discord Application ID. Obtain from Discord Developer Portal.

- `details`: *str*

- `state`: *str*

- `large_image`: *str*

- `large_text`: *str*

- `small_image`: *str*

- `small_text`: *str*

- `buttons`: *list*

- `start`: *int*

- `end`: *int*

## Methods
- ### `on_load()`
  Called when the presence is loaded.

  **Returns** -> _None_
- ### `on_update(**context)`
  Called when the presence is updated.

  **Arguments**
  - context _(dict)_: The context of the update.

  Context
  - runtime _(rpp.Runtime)_: The runtime instance.
  - steam _(rpp.Steam)_: The steam instance.

  **Returns** -> _None_

- ### `on_close()`
  Called when the presence is closed.

  **Returns** -> _None_

- ### `force_update()`
  Force update the presence. If allowed, there must be a minimum of 15 seconds difference since the last update."

  **Returns** -> _None_
