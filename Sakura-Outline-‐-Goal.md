# Default commands

> [!NOTE]
> The commands below use `!` as the prefix. The prefix will be different if you change the `Command prefix:` field.

- !goal set `number` - Sets the total goal amount to the number you put in
  - e.g. `!goal set 100` - X/100
- !goal current `number` - Sets the current goal amount to the number you put in
  - e.g. `!goal current 50` - 50/100
- !goal append `number` - Adds the number of subs to the current goal
  - e.g. `!goal append 10` - 60/100
- !goal type `sub OR donation OR cheer OR multi` - Changes goal type
  - e.g. `!goal type donation` - will make the goal react to donations
- !goal title `some title here` - Changes goal title

# Setup
`User currency display:` `Code ex. USD` `Symbol ex. $` - How should the currency symbol be displayed?

`User currency position:` `Left of amount` `Right of amount` - On which side of the amount should the currency be displayed?

`Font name: (fonts.google.com)` - Font used for the current and goal amounts.

`Goal font size: (px)` - Font size of the current and goal amounts.

`Title font name: (fonts.google.com)` - Font used for the goal title.

`Title font size: (px)` - Font size of the goal title.

`Goal width: (px)` - The horizontal width of the bar.

`Goal corner radius: (px)` - The corner radius of the widget.

`Widget scale:` - Changes the visual size of the widget.

# Commands
`Command prefix:` - The prefix you want to use for the commands. For example: `!` for `!goal set 150`

`Mods can use commands` - Should the channel moderators be able to interact with the widget via commands?

# Goal
`Goal type:` `Cheer` `Donation` `Sub` `Multi` - Which event is the goal for? `Multi` counts cheers, donations, and subscriptions.

`Partner+ Mode` - Should the widget work in a way which reflects how subs count towards the [Plus Program](https://help.twitch.tv/s/article/plus-program)?

`Current Amount` - Changes the current amount the goal is at.

`Update Current Amount` - Click this button to update the widget with the amount you wrote above.

`Goal amount:` - Changes the target goal amount.

`Update Goal Amount` - Click this button to update the widget with the amount you wrote above.

`Goal title:` -

`Update Title` - Click this button to update the widget with the title you wrote above.

# Multi Goal
Works on a point based system to unify the events. The event amount is multiplied by the values in this section.

`Tier 1 amount:` is shared between `Tier 1` subs, and `Prime` subs.

# Goal Reset
`Reset goal every:` `Day` `Week` `Month` `Year` `Decade` `Century`

`Reset Hour:` - At what time (hour) should the widget reset? (1-12)

`Hour AM/PM:` `AM` `PM`

`Reset Week Day:` `Monday` `Tuesday` `Wednesday` `Thursday` `Friday` `Saturday` `Sunday`

`Reset Day:` - On which day of the month should the widget reset the goal? (1-31)

# Milestones
`Milestone every: (%)` `Disable` `1%` `10%` `20%` `25%` `50%` `100%` - Which percentages should count as a milestone. For example: `20%`, would show up at `20%` `40%` `60%` `80%` `100%`.

`Show milestones past 100%` - Should milestones still pop-up after the goal is fulfilled?

# Animations
`Animation in:` - Goal change text animation IN

`Animation out:` - Goal change text animation OUT 

`Animation duration: (ms)` - The duration of the in/out animation in milliseconds.