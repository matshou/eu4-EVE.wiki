EveScript is an elegant code module for Paradox scripting language used in Europa Universalis IV. It can also be described as a small scripting sub-language with it's own formatting standards.

## Syntax Highlighting

Eve uses a custom [User Defined Language](http://docs.notepad-plus-plus.org/index.php/User_Defined_Languages), a feature exclusive to Notepad++ that enables syntax highlighting. Both Paradox native and Eve Syntaxes including important keywords, comments and numbers will be highlighted in soft colors to give us a better overview of our code. Syntax colors might seem washed out and difficult to see at first, but these gradients were chosen for their neutral qualities that will not cause too much strain on your eyes if you are not use to looking at code for prolonged periods of time. The overall color theme was inspired by syntax coloring used in Eclipse, the most widely used Java IDE.  

***

Element Name | Element Description |  Foreground Color | Default Font |
------------ | --------------------|:-------------------:|:--------------:|
Annotations | A Tag attached to method documentation _(@<tag>)_. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/annotations.png) | 9px
Conditions | Relational expression used for validating game values ([§](https://eu4.paradoxwikis.com/Conditions)). | ![](https://yooksi.github.io/eu4-EVE/images/keywords/conditions.png) | 9px
Identifiers | Method arguments represented as variables. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/identifiers.png) | 9px
Important comment | A comment that should stand out _(&ast;! !&ast;)_. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/comments-red.png) | 10px
Main Keywords | Keyword used for important code blocks. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/main.png) | **10px**
Methods | Prefix keyword for EVE methods. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/methods.png) | **9px**
Modifiers | Value that affects various scope attributes ([§](https://eu4.paradoxwikis.com/Modifier_list)). | ![](https://yooksi.github.io/eu4-EVE/images/keywords/modifiers.png) | 9px
Multi-line comment | A comment that spans more than one line _(/* */)_. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/comments-multi.png) | 10px
Numbers | A sequence of digits. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/strings.png) | 10px
Operators | Relational expression for code blocks. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/conditions.png) | **9px**
Parameters | Used to pass arguments in code blocks. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/parameters.png) | 10px
Scopes | The context that conditions and commands are used in ([§](https://eu4.paradoxwikis.com/Scopes)). | ![](https://yooksi.github.io/eu4-EVE/images/keywords/scopes.png) | **9px**
Single-line comment | A comment that spans a single line _(#)_. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/comments-single.png) | 9px
Strings | A sequence of characters captured with quotation marks. | ![](https://yooksi.github.io/eu4-EVE/images/keywords/strings.png) | 9px

***

You can change syntax color values in UDL manually by pressing the _"Styler"_ button above the category you want to change the color for. The new style will be automatically applied after you click OK to confirm your changes, and you will be able to see them right away. The UDL interface can be accessed in `Language -> Define your language`.

In addition to helping us navigate our code, syntax highlighting is also helping us avoid common formatting mistakes. For example: an incomplete or outright wrongly formatted syntax will not be highlighted with an expected color; a missing quotation mark around designated strings will turn every following text blue; modifier and trigger names of values that cannot be exported used in export context will not be highlighted etc. Just remember that using color association is always a preferred method of analyzing and constructing your code.

## Entry points

A script entry point is an exposed method in script code that gets called by the game in predictable ways (either through interval or on-event updates) which allows us to call our mod script methods from there. The following sections document known entry points that EveScript uses.

### On Startup

This is an *on-event* entry point that fires from for every country immediately after your load or start a new campaign.  
⚠️ *Note that It will NOT fire for player when using the loading a game inside an existing campaign.*

<span title="common/on_actions/00_on_actions.txt">📄</span> `on_startup` method in `00_on_actions.txt`

This entry point performs the following actions:

- Set global scope to player: `save_global_event_target_as = global`
- Initialize every country in the game:  `core.init_country = yes`

### Daily Pulse

This is an *interval* entry point that fires once every day for every province that has an active [province triggered modifier](https://github.com/yooksi/eu4-EVE/wiki/Dev-Notes#province-triggered-modifiers).  
Eve maintains a custom province triggered modifier in all capital provinces which is used to update countries.

<span title="common/province_triggered_modifiers/eve_prov_triggered_mods">📄</span> `capital_province` block in `eve_prov_triggered_mods.txt`

This entry point calls the following method: `core.on_daily_pulse = yes`

### Monthly Pulse

This is an *interval* entry point that fires once every month for every province that fires a [daily pulse](#daily-pulse).

<span title="common/scripted_effects/eve_core_scripts.txt">📄</span> `core.on_daily_pulse` and `core.fire_monthly_pulse` block in `eve_core_scripts.txt`

This entry point calls the following method: `core.on_monthly_pulse = yes`

### On Province Development

This is an *on-event* entry point that fires from province when it gets developed.

<span title="common/on_actions/00_on_actions.txt">📄</span> `on_<monarch power>_development` method in `00_on_actions.txt`

This entry point calls the following method: `province.develop = yes`