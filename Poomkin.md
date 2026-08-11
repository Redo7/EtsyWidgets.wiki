# Setup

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

# Auto Delete Messages

`Delete messages before they get cut off` - Should the messages be deleted before they reach the edge of the widget box?

`Auto delete distance: (px)` - How many pixels before the edge of the widget box should the messages get deleted?

# Typography

`Font name` - Name of the font you want to use. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Font size` - Font size in pixels. This also changes the scale of the widget.

`Emote size` - Emote size in pixels

`Emote only size` - Emote only message size in pixels


# Customization

**Tip** You can click on the colored circle to open a color palette for easier configuration.

`Background color` - Background color

`Background alt color` - Username background color

`Border color` - Border and alert highlight outline color

`Text color` - Text color

`Text alt color` - Username color

`Alert accent color` - Alert accent color

# Typography

`Font name` - Name of the font you want to use. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Font size` - Font size in pixels. This also the base value of the EM unit.

`Emote size` - Emote size in pixels

`Emote only size` - Emote size in pixels when the message consists only of emotes

# Badges

`Show badges next to usernames` - Should badges be displayed next to usernames

`Badge size` - Badge size in pixels

`Gap between badges` - Gap between badges in pixels

# Alerts

`Show follows` - Should follower alerts be shown? ex. `sigmacw just followed!`

`Show subscriptions` - Should subscription alerts be shown? ex. `WatermelonTortoise just subscribed!`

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

# Test Messages

`Regular` - Displays a fake regular user message

`Subscriber` - Displays a fake subscriber message

`VIP` - Displays a fake VIP message

`Moderator` - Displays a fake moderator message

`Broadcaster` - Displays a fake broadcaster message

`Emote Only` - Displays a fake message which contains only an emote

`Reply` - Displays a fake regular viewer message, and a fake broadcaster reply

# Fields

`Check for updates 'onWidgetLoad'` - Should the widget automatically check for updates whenever it is loaded?

`CHECK FOR UPDATES` - Make the widget check for an update