Variables in `:root` can be moved into a respective :root.theme- selector to have their setting applied per-theme and vice versa. 
All variables existing in `:root, .theme-dark, .theme-light {}` are constant regardless of the current theme. 



# Unity

## General



## Gaps

`--unity-gaps: ;`
> Toggle for gaps between ui elements (guilds, sidebar, notices, chat).
Set to 0 to disable, else set to 1 or greater to enable. All margin/inset variables (that aren't for settings modal) will do nothing while this is set to 0.
<br>

`--unity-inset: ;`
> Width of gap between sidebar/guild list/chat/panels as well as the edges of the window.

### Guild List

`--guilds-margin-left: ;`
> How far to push the guilds list from the left edge. 
<br>

`--guilds-top-bottom-inset: ;` 
Set this if you want the guild list to have a margin on the top and bottom that's independent from --unity-inset. value in px preferred. While this is unset, the guild list will have the same top/bottom margin as --unity-inset. macOS users will have a specific margin at the top when unset to avoid having guild list content appearing below window buttons.



## Backgrounds

## Borders

## Chat Bubbles

## Settings Modal

