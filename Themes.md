Variables in `:root` can be moved into a respective :root.theme- selector to have their setting applied per-theme and vice versa. 
All variables existing in `:root, .theme-dark, .theme-light {}` are constant regardless of the current theme. 


Things to note:
1. All background images must be in the format of url("link-to-image"). Ideally you should encode images in base64 to avoid unneeded reloading and network usage. A tool to do so can be found [here.](https://base64.guru/converter/encode/image) Choose CSS background image as the output and use the `url();` portion.
2. Blur will not render/appear unless you have a transparent color or a background image.
3. Background images can be used at the same time as colors in this theme. If your color has alpha (transparency) it will tint the background image to that color (aka multiplying the values). For your background image to be visible, you must have the elements background color set to `transparent` or a transparent color.
> Example: `--chat-background-color: transparent` or `--chat-background-color: rgba(0,0,0,0)`
4. Borders will not appear if you don't have a color set. Borders can have transparency as well.
- If you would like a transparent color, I suggest using rgba(). The format is `rgba(red,green,blue,alpha)`, where red, green and blue can be from 0-255 and alpha can be from 0-1. (alpha is how opaque the color should be)
5. Setting border widths to `0` is the same as disabling them.
6. Comment out variables in the theme.css file if you want to use the default value.
7. To save time, you can reuse a value of a variable across the theme by using `var(--variable-name)`.

- ex. 
`--sidebar-border-color: var(--guilds-border-color);`

8. The current accent color can be reused as a single color. its variable is `var(--brand-experiment)`

"guilds" refers to the server list. <br>
"Sidebar" refers to the channel/chats list. <br>
"panels" refers to the area where your username and VC controls appears.<br>
"chat" is either the chat area or whatever exists to the right of the sidebar. <br>
"threads" refer to open forum posts.

***


# Unity

## Colors

`--unity-accent-hue` <br>
`--unity-accent-saturation` <br>
`--unity-accent-lightness`
> These three variables control the accent color of the theme. Convert your desired color to hsl and replace the respective values. 
<br>

`--unity-background-primary` <br>
`--unity-background-primary-rgb` <br>
`--unity-background-secondary` <br>
`--unity-background-secondary-alt` <br>
`--unity-background-secondary-rgb` <br>
`--unity-background-tertiary` <br>
`--unity-background-tertiary-rgb`
> These background colors override discord's stock ones. Ideally you should set these based on the theme unless you want both light and dark to have the same colors. Primary should be the darkest color, while secondary is brighter and tertiary is the brightest. Secondary-alt should be somewhere in between secondary and tertiary. RGB values should be in the format of `x,y,z`, meaning you **shouldn't** wrap your color in `rgb()`. The RGB version of colors are used across the theme when an alpha is needed.
<br>

`--unity-badge-color`
> Background color for badges and new mention notices.

## General

`--unity-background-image` <br>
`--unity-background-color`
> Background for area behind the UI. This will only be visible if you're using `--unity-opacity`, transparent colors for elements or gaps. 
<br>

`--unity-floating-blur-radius`
> How much to blur backgrounds of menus and other floating items.
<br>

`--unity-opacity`
> How transparent the main UI should be. Note: this changes the opacity of Sidebar/Guild List/Panels and Chat elements, meaning this applies to text and not just backgrounds. Values should be a percentage or from `0` to `1`. 
<br>

`--unity-border-radius`
> How much to round (most) ui elements. A few are currently set to be circular.
<br>

`--unity-custom-font`
> Custom font for the theme if you have the font installed or imported in CSS. Theme uses Samsung One by default. 

## Gaps

`--unity-gaps`
> Toggle for gaps between ui elements (guilds, sidebar, notices, chat).
Set to 0 to disable, else set to 1 or greater to enable. All margin/inset variables (that aren't for settings modal) will do nothing while this is set to 0. Setting this to 0 will also disable all borders.
<br>

`--unity-inset`
> Width of gaps between Chat/Sidebar/Guild List as well as the edges of the window.

## Guild List

`--guilds-margin-left`
> How far to push the guilds list from the left edge. 
<br>

`--guilds-top-bottom-inset` 
> Set this if you want the guild list to have a margin on the top and bottom that's independent from `--unity-inset`. value in px preferred. While this is unset, the guild list will have the same top/bottom margin as `--unity-inset`. macOS users will have a specific margin at the top when unset to avoid having guild list content appearing below window buttons.
<br>

`--guilds-border-width`
> Width of border for guild list (use a value in px).
<br>

`--guilds-border-color`
> Color of border for guild list.
<br>

`--guilds-background-color` <br>
`--guilds-background-image`
> Backgrounds for area behind guild list.
<br>

`--guilds-background-blur`
> How much to blur the background of the guild list (in px).

## Sidebar

`--sidebar-border-width`
> Width of border for sidebar (use a value in px).
<br>

`--sidebar-border-color`
> Color of border for sidebar.
<br>

`--sidebar-background-color` <br>
`--sidebar-background-image`
> Backgrounds for area behind sidebar.
<br>

`--sidebar-background-blur`
> How much to blur the background of the sidebar (in px).

## Panels 

`--panels-border-width`
> Width of border for panels (use a value in px).
<br>

`--panels-border-color`
> Color of border for panels.
<br>

`--panels-background-color` <br>
`--panels-background-image`
> Backgrounds for area behind panels.
<br>

`--panels-background-blur`
> How much to blur the background of panels (in px).

## Chat

`--chat-border-width`
> Width of border for chat (use a value in px).
<br>

`--chat-border-color`
> Color of border for chat.
<br>

`--chat-background-color` <br>
`--chat-background-image`
> Backgrounds for area behind chat.
<br>

`--chat-background-blur`
> How much to blur the background of chat (in px).

## Threads 

`--threads-margin-right`
> How far over to move floating threads from the right edge.
<br>

`--threads-border-color`
> Color of border for threads.
<br>

`--threads-border-width`
> Width of border for threads (use a value in px).


## Chat Bubbles

`--unity-chat-bubble`
> Set to 1 to enable chat bubbles, set to 0 to disable.
<br>

`--unity-chat-bubble-background-color` <br>
`--unity-chat-bubble-border-color` <br>
`--unity-chat-bubble-code-background-color`
> Self-explanatory. Code background is the background for codeblocks.

`--unity-chat-bubble-max-width`
> Maximum width of a chat bubble (use a percentage to be relative to chat width)
<br>

`--unity-chat-bubble-border-radius`
> How much to round chat bubbles (px or percentage).
<br>

`--unity-chat-bubble-box-shadow-h-offset` <br>
`--unity-chat-bubble-box-shadow-v-offset`<br>
`--unity-chat-bubble-box-shadow-blur`
<br>

`--unity-chat-bubble-box-shadow-color-h`<br>
`--unity-chat-bubble-box-shadow-color-s`<br>
`--unity-chat-bubble-box-shadow-color-l`<br>
`--unity-chat-bubble-box-shadow-color-a`
> Shadow adjustments for chat bubbles. Shadow color should ideally be set based on your theme. 

## Settings Modals

`--unity-settings-icons`
> Set to `1` to enable icons in User Settings. Set to `0` to disable.
<br>

`--unity-settings-icon-size`
> Size of icons in User Settings.
<br>

`--hide-ui-settings-open`
> Set to `1` to hide the main user interface when any settings overlays (User Settings/Server Settings/Thread Settings) are present. 
<br>

`--settings-margin`
> How large the gap between the Settings window and window edge should be. By default, this is relative to the viewport (window) size. (vh/vw sizes prefered.)
<br>

`--settings-bg-blur-radius`
> How intense the background blur should be when settings are open.
<br>
