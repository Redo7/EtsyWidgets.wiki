# Setup

`Font name` - Name of the font you want to use. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Alert username font name:` - Name of the font you want to use for the username on alerts. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Alert signature font name:` - Name of the font you want to use for the signature on alerts. You can find the list of available fonts on [fonts.google.com](https://fonts.google.com)

`Font size` - Font size in pixels. This also changes the scale of the widget.

`User currency type:` `Code ex. USD` `Symbol ex. $`

`User currency position` - Should the text in `Currency Symbol` be displayed `left of amount` or `right of amount`?

`Chat Direction`
* *Ascending* - Messages start appearing at the bottom and go up as other messages flow in
* *Descending* - Messages start appearing at the top and go down as other messages flow in

`Chat padding: (px)` - How many pixels of blank space should be added around the widget? This is used to prevent messages clipping outside of the widget bounds when they're animated in.

`Message gap` - How many pixels of empty space should be added between messages

`# of messages visible simultaneously` - Maximum number of messages visible at the same time

`Hide after #s (999 to disable)` - How many seconds should a message stay on screen? Set it to 999 to make them stay on permanently

`Smooth scroll duration: (ms, 0 to disable)` - How quickly should the chat smoothly scroll in new messages?

`Ignored users: (separated by comma)` - Users which messages you don't want to appear on the widget. Usernames separated by comma (ex. some-user, some-bot)

# Animations

`Animation In` - Animation used for appearing messages

`Animation Out` - Animation used for disappearing messages
* Used when the amount of total messages visible on screen is greater than the amount set in `# of messages visible simultaneously`
* Used when the amount of time set in `Hide after #s (999 to disable)` passes

`Animation Duration` - How long should the `In` and `Out` animations last? Measured in milliseconds. (1s = 1000ms)

`Text animation:` `Fade in - Up` `Fade in` `Custom` `None` - Use pre-made text animation? Custom uses values used in the `X`, `Y`, `Scale`, `Scale X`, `Scale Y`, `Rotation`, `Skew`, `Opacity`, and `Font weight` fields.

`Split text animation by:` `Characters` `Words`

`Text animation duration: (s)` - Animation duration of a single character/word

`Text animation offset: (s)` - The amount of time between subsequent animation of characters/words (stagger)

`Text animation Easing:` - The easing function the text animation should use. For visual examples see https://gsap.com/docs/v3/Eases/

`Text Animation Easing: (custom)` - A custom easing function. Requires parameters to be provided. For example `elastic.out(1,0.4)`. See https://gsap.com/docs/v3/Eases/.

`Animate message height from 0px` - Should the text be animated from 0 height?

> [!IMPORTANT]
> The fields below are the starting values of the animation.
> The text will animate from the starting values to its defaults

`X: (px)` - X (horizontal) offset

`Y: (px)` - Y (vertical) Offset

`Scale: (factor)` - X (horizontal) and Y (vertical) Scale

`Scale X: (factor)` - X (horizontal) Scale

`Scale Y: (factor)` - Y (verticl) Scale

`Rotation: (degree)` - Angle

`Skew: (degree)` - The tilt

`Opacity: (%)` - How opaque should the text be at first

`Font weight:` - How thick the font should be at first

# Auto Delete Messages

`Delete messages before they get cut off` - Should the messages be deleted before they reach the edge of the widget box?

`Auto delete distance: (px)` - How many pixels before the edge of the widget box should the messages get deleted?

# Role Icons
`Subscriber icon source:` `None` `Avatar` `Badge` `Icon` - What type of icon should be used for the subscribers?

`VIP icon source:` `None` `Avatar` `Badge` `Icon` - What type of icon should be used for the VIPs?

`Moderator icon source:` `None` `Avatar` `Badge` `Icon` - What type of icon should be used for the moderators?

`Broadcaster icon source:` `None` `Avatar` `Badge` `Icon` - What type of icon should be used for the broadcaster?

`Badge size: (px)` - Size of the badges in pixels

`Icon size: (px)` - Size of the icons in pixels

`Sub Icon BG` - Color of the circle behind the subscriber's icon

`VIP Icon BG` - Color of the circle behind the VIP's icon

`Moderator Icon BG` - Color of the circle behind the moderator's icon

`Broadcaster Icon BG` - Color of the circle behind the broadcaster's icon

`Avatar size: (px)` - The size of the avatars in pixels

# Colors

`Theme`: `Custom` `Regular` `Role color` - Where should the colors be sourced from?
- `Custom` - Custom colors from this group
- `Regular` - Uses the same default colors for everyone
- `Role color` - Uses default colors according to the role of the sender

### This set of fields is repeated for every role.

> [!TIP]
> You can click on the colored circle on the left of the color code to open a color picker.

`{ROLE}: BG` - Background color (between the message box and the outline)

`{ROLE}: Outline` - Color of the outline

`{ROLE}: Msg-bg-1` - 1st color of the message box gradient

`{ROLE}: Msg-bg-2` - 2nd color of the message box gradient

`{ROLE}: Text` - Color of the message text

`{ROLE}: Username` - Username color

`{ROLE}: Accent` - Accent color for details

`{ROLE}: Shadow` - Color of the message shadow ("depth" effect)

# Messages

`Stretch message background:`
* *To 100% of widget width* - Force messages to always take up 100% of available space
* *To fit message width* - Messages will only be the size of the their contents

`Message word break:` `Break word` `Break all` - When a message reaches the end of the widget and is about to enter into a new line, should the entire word be moved, or should only the overflowing letters be moved?

`Note:` The above setting does not work with text animations.

`Show messages starting with "!"` - Should messages starting with "!" be visible on the widget?

`Emote size` - Emote size in pixels

`Emote only size` - Emote only message size in pixels

`Emote quality:` `Low` `Medium` `High` - What quality should the emote images be loaded in?

`Emote-only emote quality:` `Low` `Medium` `High` - What quality should the emote images be loaded in for emote only messages?

> [!NOTE]
> Higher quality settings may lead to longer load times for emotes.
> Only the initial load will be longer, your browser will cache them, and then they will be displayed instantaneously.

# Badges

`Show badges` - Should the badge be shown for subscribers?

`Badge size: (px)` - Size of the sub badge

# Alerts

`Show avatars` - Should people's avatars be visible on alerts?

> [!CAUTION]
> This feature is always disabled for follower alerts to prevent an easy way for bad actors to try and ban the streamer by setting avatars which are against TOS. This does not mean they will not try and use it for other alerts.
>
> I am not responsible for any bans.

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

`Follow sound` - Sound file playing when the follow/YouTube subscription alerts happen

`Sub sound` - Sound file playing when the subscription/resubscription/gifted sub(s)/membership/gifted membership(s) alerts happen

`Tip sound` - Sound file playing when the tip/superchat/supersticker alert happens

`Cheer sound` - Sound file playing when the cheer alert happens

`Raid sound` - Sound file playing when the raid alert happens

`Follow sound volume` - How loud will the sound play. Set to 0 in order to mute

`Sub sound volume` - How loud will the sound play. Set to 0 in order to mute

`Tip sound volume` - How loud will the sound play. Set to 0 in order to mute

`Cheer sound volume` - How loud will the sound play. Set to 0 in order to mute

`Raid sound volume` - How loud will the sound play. Set to 0 in order to mute

# Live Preview
`Live preview (disable before use)` -

`Regular` - Sends a random message from a regular viewer

`Subscriber` - Sends a random message from a subscriber

`VIP` - Sends a random message from a VIP

`Moderator` - Sends a random message from a Moderator

`Broadcaster` - Sends a random message from a broadcaster

`Emote Only` - Sends a random message which contains only emotes

`Reply` - Sends a random message with a reply attachment

# Fields

`Check for updates 'onWidgetLoad'` - Should the widget check for updates when it's initialized. That includes launching OBS, changing scenes in OBS, opening the StreamElements overlay, or adding the widget to an OBS scene

`CHECK FOR UPDATES` - Manually make the widget check for updates