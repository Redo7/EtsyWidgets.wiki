# Setup

`Currency Symbol` - Symbol used in donation alerts

`User currency position` - Should the text in `Currency Symbol` be displayed `left of amount` or `right of amount`?

`Chat Direction`
* *Ascending* - Messages start appearing at the bottom and go up as other messages flow in
* *Descending* - Messages start appearing at the top and go down as other messages flow in

`Message gap` - How much pixels of empty space should be added between messages

`Stretch message background:`
* *To 100% of widget width* - Force messages to always take up 100% of available space
* *To fit message width* - Messages will only be the size of the their contents

`# of messages visible simultaneously` - Maximum number of messages visible at the same time

`Hide after #s (999 to disable)` - How many seconds should a message stay on screen? Set it to 999 to make them stay on permanently

`Smooth scroll duration: (ms, 0 to disable)` - How quickly should the chat smoothly scroll in new messages?

`Ignored users: (separated by comma)` - Users which messages you don't want to appear on the widget. Usernames separated by comma (ex. some-user, some-bot)

`Show messages starting with "!"` - Should messages starting with "!" be visible on the widget?

`Show pronouns` - Should pronouns be displayed next to the chatters username?
* Requires the chatter to have logged in to [pronouns.alejo.io](https://pronouns.alejo.io/).
* If the chatter has not done that, the text will not be displayed for them.

# Animations

`Animation In` - Animation used for appearing messages

`Animation Out` - Animation used for disappearing messages
* Used when the amount of total messages visible on screen is greater than the amount set in `# of messages visible simultaneously`
* Used when the amount of time set in `Hide after #s (999 to disable)` passes

`Animation Duration` - How long should the `In` and `Out` animations last? Measured in milliseconds. (1s = 1000ms)

`Word Animation` - Animation used for message contents

`Word Animation Duration` - How long should the word animation last? Measured in milliseconds. (1s = 1000ms)

`Word Animation Offset` - What's the delay between the individual word animations? Each message content is split into `words` / `emotes` / `mentions`. This is the delay between each animation. Measured in milliseconds. (1s = 1000ms)

# Theme

`Theme:`
* *Default* - Default theme
* *Custom* - Uses colors from the fields below this dropdown

`Sub Icon BG` - Color used for the sub icon's background. Make it fit your sub badges for best look!

> [!TIP]
> You can click on the colored circle on the left of the color code to open a color picker.

# Auto Delete Messages

`Delete messages before they get cut off` - Should the messages be deleted before they reach the edge of the widget box?

`Auto delete distance: (px)` - How many pixels before the edge of the widget box should the messages get deleted?

# Typography

`Font name` - Name of the font you want to use. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Font size` - Font size in pixels. This also changes the scale of the widget.

`Emote size` - Emote size in pixels

`Emote only size` - Emote only message size in pixels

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