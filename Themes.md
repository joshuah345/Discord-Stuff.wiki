Variables in `*[class*="theme"]` can be moved into a respective `*.theme-` selector to have their setting applied per-theme and vice versa. 
All variables present under `*[class*="theme"]` are applied regardless of the current theme. Nitro themes aren't supported at the current moment.


Things to note:
- All background images must be in the format of url("link-to-image"). Ideally you should encode images in base64 to avoid unneeded reloading and network usage. A tool to do so can be found [here.](https://base64.guru/converter/encode/image) Choose CSS background image as the output and use the `url();` portion.
- Blur will not render/appear unless you have a transparent color or a background image.
- Background images can be used at the same time as colors in this theme. If your color has alpha (transparency), or if you set a color and image at the same time it will tint the background image to that color (aka multiplying the values).
- Borders will not be visible if you don't have a color set. Borders can have transparency as well.
- If you would like a transparent color, I suggest using rgba(). The format is `rgba(red,green,blue,alpha)`, where red, green and blue can be from 0-255 and alpha can be from 0-1 or a percentage. (alpha is how opaque the color should be)
- Setting border widths to `0` is the same as disabling them.
- Comment out variables in the theme.css file or use `unset` if you want to use the default value.
- To save time, you can reuse a value of a variable across the theme by using `var(--variable-name)`.
- Gradients are valid values for background image variables (not colors). these can't be combined with a typical image unfortunately.
- For Main app transparency to be visible, Unity's main background (`--unity-background-color`) must be set to a color that isn't fully opaque, nor can you have a background image (at the moment).

- ex. 
`--sidebar-border-color: var(--guilds-border-color);`

- The current accent color can be reused as a single color. its variable is `var(--brand-experiment)`

"guilds" refers to the server list. <br>
"sidebar" refers to the channel/chats list. <br>
**NEW IN v.1.0.0** | "base" is the container that groups the sidebar, panels and chat elements <br>
"panels" refers to the area where your username and VC controls appear.<br>
"chat" is either the chat area or whatever exists to the right of the sidebar. <br>
"threads" refer to open forum posts and open threads. <br>
**NEW IN v.1.0.0** | "header" is for the area where tabs, tools and the channel description reside.

***


# Unity

## Colors

`--unity-accent-hue` <br>
`--unity-accent-saturation` <br>
`--unity-accent-lightness`
> These three variables control the accent color of the theme. Convert your desired color to HSL and replace the respective values. 
<br>

`--unity-background-primary` <br>
`--unity-background-primary-rgb` <br>
`--unity-background-secondary` <br>
`--unity-background-secondary-alt` <br>
`--unity-background-secondary-rgb` <br>
`--unity-background-tertiary` <br>
`--unity-background-tertiary-rgb`
> These background colors override discord's stock ones. Ideally you should set these based on the theme unless you want both light and dark to have the same colors. Primary should be the darkest color, while secondary is brighter and tertiary is the brightest. Secondary-alt should be somewhere in between secondary and tertiary. RGB values should be in the format of `r,g,b`, meaning you **shouldn't** wrap your color in `rgb()`. The RGB version of colors are used across the theme when an alpha is needed. secondary-alt should have a brightness between secondary and tertiary.
<br>

`--unity-badge-color`
> Background color for badges and new mention notices.

## General

`--unity-background-image` <br>
`--unity-background-color`
> Background for area behind the interface. This will only be visible if you're using `--unity-opacity`, transparent colors for elements or gaps. 
<br>

`--unity-background-floating`
> Background color for floating objects (menus, dropdowns, tooltops, popouts)
<br>

`--unity-floating-blur-radius`
> How much to blur backgrounds of menus, dropdowns and other floating items.
<br>

`--unity-opacity`
> How transparent the main UI should be. Note: this changes the opacity of all main elements, meaning this applies to text and not just backgrounds. Values should be a percentage or a value between `0` to `1`. 
<br>

`--unity-border-radius`
> How much to round (most) ui elements. A few are currently set to be circular.
<br>

`--unity-custom-font`
> Custom font for the theme if you have the font installed or imported in CSS. Theme uses Samsung One by default. 

## Gaps

`--unity-gaps`
> Toggle for gaps between UI elements (guilds, sidebar, panels, notices, chat).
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

## Base 

`--base-border-width`
> Width of border for base group (use a value in px).
<br>

`--base-border-color`
> Color of border for base group.
<br>

`--base-background-color` <br>
`--base-background-image`
> Backgrounds for area behind base group.
<br>

`--base-background-blur`
> How much to blur the background of the base group (in px).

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

<br>

`--threads-border-color`
> Color of border for threads.
<br>

`--threads-border-width`
> Width of border for threads (use a value in px).

## Headers

`--header-background-color` 
> Background color for area behind headers.
<br>

`--header-background-blur`
> How much to blur the background of the header (in px).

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

All options for settings including icons and the modal option has been removed in v1.
Due to changes within Discord, settings icons have been broken and i have not yet fixed them.
The modal option only worked properly up to a certain viewport with and better implementations exist.