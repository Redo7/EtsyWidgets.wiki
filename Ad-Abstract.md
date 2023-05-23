# Setup
`Display chat preview` - Toggles the visibility of pre-made messages. **Disable this in order for the chatbox to work!** This should only be enabled for configuration purposes.

`Chat style` - Toggle between `Regular` and `Compact` message styles.

`Currency Symbol` - Symbol used in donation alerts

`User currency position` - Should the text in `Currency Symbol` be displayed `left of amount` or `right of amount`?

`Chat Direction`
* *Ascending* - Messages start appearing at the bottom and go up as other messages flow in
* *Descending* - Messages start appearing at the top and go down as other messages flow in

`Message gap` - How much pixels of empty space should be added between messages

`# of messages visible simultaneously` - Maximum number of messages visible at the same time

`Hide after #s (999 to disable)` - How many seconds should a message stay on screen? Set it to 999 to make them stay on permanently

`Ignored users: (separated by comma)` - Users which messages you don't want to appear on the widget. Usernames separated by comma (ex. some-user, some-bot)

`Show messages starting with "!"` - Should messages starting with "!" be visible on the widget?

`Show pronouns` - Should pronouns be displayed next to the chatters username?
* Requires the chatter to have logged in to [pronouns.alejo.io](https://pronouns.alejo.io/).
* If the chatter has not done that, the text will not be displayed for them.

`Animation Duration` - How long should the `In` and `Out` animations last? Measured in milliseconds. (1s = 1000ms)

`Animation In` - Animation used for appearing messages

`Animation Out` - Animation used for disappearing messages
* Used when the amount of total messages visible on screen is greater than the amount set in `# of messages visible simultaneously`
* Used when the amount of time set in `Hide after #s (999 to disable)` passes

# Theme

`Theme` - Contains pre-set themes, as well as a `custom` option.
* *Custom* - Will use the values from the other fields in the `Theme` category.
**Tip** You can click on the colored circle to open a color palette for easier configuration.

`Background Color #1` | `Background Color #2` - Used for the background gradient, as well as the blob in the bottom right.
`Accent Color #1` | `Accent Color #2` - Used for the accented details. Only used on alerts.
`Glow Color` - Used for the glow in bottom left. Only used on alerts.
`Wave Color` - Used for the background wave. Only used on alerts.
`Detail Color` - Used for smaller details. Only used on alerts.
`Glow Blur` - How much should the glow be blurred?
`Accent colors blend mode` - Blending mode of accented details. For more information read [mix-blend-mode - CSS: Cascading Style Sheets](https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode)

`Glow colors blend mode` - Blending mode of the glow. For more information read [mix-blend-mode - CSS: Cascading Style Sheets](https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode)

# Borders

`Broadcaster Color` - What color should the border of a broadcaster be?

`Moderator Color` - What color should the border of a moderator be?

`VIP Color` - What color should the border of a VIP be?

`Sub Color` - What color should the border of a subscriber be?

`Always use default color` - Will use `Background Color #1` for all message borders.

# Typography

`Font name` - Name of the font you want to use. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Font size` - Font size in pixels. This also changes the scale of the widget.

`Font weight` - How thick should the font be? (Value 100-1000)

`Username weight` - How thick should the username font be? (Value 100-1000)

`Emote size` - Emote size in pixels

`Font color` - Color used for chat messages

`Username color` - Color used for usernames

`Username highlight color` - Color used for username mentions in the chat

`Pronouns color` - Color used for pronouns

# Badges

`Show badges next to usernames` - Should badges be displayed next to usernames

`Gap between badges` - How many pixels of empty space should be between each badge

# Messages

`Message separator symbol` - What symbol should be used between the user group and the message? Leave blank to hide.

`Corner radius` - How round should the corners be? Value in pixels.

`Border size` - Thickness of the message border in pixels.

`Regular message elements gap` - Gap between regular message elements.

`Compact message elements gap` - Gap between compact message elements.

`Message text shadow` - CSS's text-shadow property
* Syntax: `offset-X offset-Y blur-radius`
###### Offset-X - How many pixels should the shadow be moved on the X axis
###### Offset-Y - How many pixels should the shadow be moved on the Y axis
###### Blur-radius - How blurry should the shadow be

`Message text shadow color` - What color should the message text shadow be? Set to `rgba(0, 0, 0, 0)` to hide the shadow entirely.

`Alert text shadow` - CSS's text-shadow property
* Syntax: `offset-X offset-Y blur-radius`
###### Offset-X - How many pixels should the shadow be moved on the X axis
###### Offset-Y - How many pixels should the shadow be moved on the Y axis
###### Blur-radius - How blurry should the shadow be

`Alert text shadow color` - What color should the alert's text shadow be? Set to `rgba(0, 0, 0, 0)` to hide the shadow entirely.

# Alerts

`Show follows` - Should follow alerts be shown? ex. `Redo_7 just followed!`

`Show subscriptions` - Should subscription alerts be shown? ex. `sigmacw just subscribed!`

`Show Resubscriptions` - Should resubscription alerts be shown? ex. `Melonturtle subscribed for 2 months!`

`Show gifted subscriptions (Direct)` - Should direct gifted subscription alerts be shown? ex. `Fletscherrr gifted a sub to eternum!`

`Show gifted subscriptions (Bulk)` - Should bulk gifted subscription alerts be shown? ex. `Faltri gifted 5 subs`

`Show donations` - Should donation alerts be shown? ex. `geometriccs donated $10!`

`Minimum donation amount to display` - Only donations where the amount is higher than what is set here will be displayed

`Show cheers (Bits)` - Should cheer alerts be shown? ex. `aerlya cheered X1000!`

`Minimum cheer amount to display` - Only cheers where the amount is higher than what is set here will be displayed

`Show raids` - Should raid alerts be shown? ex. `xootynator is raiding with 300 viewers!`

# Sound

`Alert sound` - Sound file playing when the alert happens

`Alert sound volume` - How loud will the sound play. Set to 0 in order to mute

# Fields

`Check for updates 'onWidgetLoad'` - Should the widget check for updates when it's initialized. That includes launching OBS, changing scenes in OBS, opening the StreamElements overlay, or adding the widget to an OBS scene

`CHECK FOR UPDATES` - Manually make the widget check for updates