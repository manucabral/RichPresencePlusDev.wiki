
# Presence
Abstract class for creating a new presence.
## Attributes

- ### `name`: str
  The name of the presence.

- ### `author`: str
  The author of the presence.

- ### `web`: boolean
  If the presence uses web (interacts with the browser). Default is false.

- ### `enabled`: boolean
  If the presence is enabled. Default is true.

- ### `running`: boolean
  If the presence is running.

- ### `update_interval`: int
  The presence update interval, default is 3 seconds.

- ### `metadata_file`: boolean
  If the presence uses the metadata file (recommended to set to true). The default is false.

- ### `dev_mode`: boolean
  If the presence is in development mode.

- ### `client_id`: str
  The presence Discord Application ID. Obtain from Discord Developer Portal.

- ### `details`: str
  A brief string describing the main activity, e.g., "Playing Rocket League".

- ### `state`: str
  Additional information about the user's current state, e.g., "In a match".

- ### `large_image`: str
  The name or url of the large image to display on the left side of the presence.

- ### `large_text`: str
  Tooltip text that appears when hovering over the large image.

- ### `small_image`: str
  The name or url of the small image displayed on the right side of the presence.

- ### `small_text`: str
  Tooltip text that appears when hovering over the small image.

- ### `buttons`: 
  A list of buttons with label and url for interactive actions.

- ### `start`: int
  A Unix timestamp indicating when the activity starts.

- ### `end`: int
  A Unix timestamp indicating when the activity ends (optional).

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
