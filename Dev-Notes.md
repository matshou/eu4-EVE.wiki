><p align="justify">This page is a list of my personal observations while working with Paradox's scripting language and developing EVE. It's primary purpose is to serve as a reminder about both present and past issues and solutions, but I am happy if anyone else finds this useful for their own projects.</p>

***

### Null Variables
I've recently discovered that when saving game, variables that hold a value of **0** will not get written inside a save file. Not only will their values not get saved, but their names as well.

At first this sounds bad, but is actually good news, as we don't have to worry so much about declaring temporary local variables knowing they will essentially be erased and cease to exist on next load. However it also means that permanent custom variables that hold null values need to be manually re-declared on every load.

Undeclared variables will **not** display in GUI and cannot be used in log print commands. 

Upon changing an undeclared variable by either adding, subtracting, dividing or multiplying it will behave like it was declared with a null value and comply with the operation. It will also exhibit the same behavior when compared with other variables and values. 

The conclusion here is that this will only affect GUI values and log print commands. If you're not using these elements then you shouldn't worry about it, otherwise remember to re-initialize variables used in these situations on every game load.

* [Link to the issue](https://github.com/yooksi/eu4-EVE/issues/15)
* [Example solution](https://github.com/yooksi/eu4-EVE/commit/f467a5f7413de65c2738698df7a15b9b0df1edab)

***

### Variable Arithmetic Triggers
These types of variable formats are used within triggers to export variables whilst in a trigger scope. To demonstrate the potential and limitations of this format here's a moderately complex example of checking if raising the current vassal tax income for some calculated value will exceed _100%_:

```
variable_arithmetic_trigger = {

	export_to_variable = {
		variable_name = income
		value = modifier:vassal_income
	}
	export_to_variable = {
		variable_name = rate_value
		value = 0
	}

	set_variable = { which = rate_value which = vassal_tax_rate }
	change_variable = { which = rate_value value = 1 }
	multiply_variable = { which = rate_value value = 0.1 }
	change_variable = { which = income which = rate_value }
	
	is_var_less_than_val = { VAR = income VAL = 1 }
}
```
As with the example above, variable arithmetic triggers are very useful in scripted triggers where we sometimes need to manipulate variables before we can evaluate some conditions. Let's explore the features and limitations of using this type of triggers:

#### Features
- Only method of declaring local variables.
- Able to manipulate variables as effects.
- Can export modifier and trigger values.
- Can freely print log messages.
- Can use custom tooltips.

#### Limitations
- Unable to change variables or call scripts outside of trigger scope.
- Each new variable in scope has to be declared with _'export_to_variable'_.
- Not recommended for complex usage in scripted triggers.

Note how we had to declare variable _'rate_value'_ with exporting it in the local trigger scope before we could set it to a different value or variable value in this case. Yes, we can read variables outside trigger scope but we are unable to change them in any way, in addition to being unable to call any script method. This is a bit bothersome as we have to copy content from methods creating more clutter in code.

The biggest downfall here however is that when it's used in scripted triggers it will get called very frequently (sometimes up to 50 times or more per day) even when not displayed in GUI. So it's important to micro-optimize them whenever possible.

Read more about variable arithmetic triggers on the [paradoxwikis](https://eu4.paradoxwikis.com/Variables#Variable_Arithmetic_Trigger).

***

### AI Factor

According to this [comment](https://www.reddit.com/r/EU4mods/comments/9pm438/help_ai_will_do_modifiers/e82xyg0/) on Reddit AI factor modifiers are multiplicative when applied to the base factor:

> all the modifiers are multiplied together to get the final result for what chance the AI has to take an idea set. To take the vanilla innovative for example; if an AI has say, 25 cities, then it has 1 * 0.3 * 2 = 0.6 weightto take innovative. The 0.6 isn't a dead 60% chance to take the idea set though, it's just the value of the weight that the AI will add up with all the other ideas sets and then choose from. 

For example when deciding which event option to choose the AI will use factors defined in `ai_chance` event block. The first factor defined sets the base chance value that is further modified by following factors in `modifier` blocks. These modifiers are multipliers that are **directly** applied to base chance value. This means that an option will never be chosen by AI if at least one respected modifier factor has a null value.

However this should be true for all AI factor based decision making.

***

### Tag List
In our context a tag list is a list of important keywords used in code structure that either store information or encapsulate parts of code, like methods, variables or classes being a simple example. The list is compiled by parsing currently loaded files searching for custom tags with user defined regex rules and displays results in a dockable window. Notepad++ offers two tag list systems that can make our development much easier: 

- [Cookifier](https://sourceforge.net/projects/sourcecookifier/): an old yet powerful and highly customizable plugin with GUI support. 
- [FunctionList](https://notepad-plus-plus.org/features/function-list.html): Notepad's similar but less powerful native system used exclusively for classes and functions. 

In both cases we get full control over regex definitions and out of the box support for popular programming languages, however notepad's native FunctionList only supports class and function members and does so in a very static way where we are unable customize them. Cookifier on the other hand allows us to have more then 50 tag types to display in addition to having a great deal of customization options. Tag types can be modified by changing their icon, text color and order in which they appear in treeview. It also comes with a GUI, a welcome change to working in the dark.

With that said Cookifier clearly sounds like a preferred choice for most people, however it comes with some important limitations: 

- It is only available for _x32_ bit versions of Notepad++, so if you are using a _x64_ bit version you will either have to downgrade your installation or have a separate version manually installed somewhere on your drive.
- It is no longer being updated, which means that it could suddenly become unusable in the future.
- Not very user friendly due to a lack of documentation and a moderately sharper learning curve.
- Not all regex syntax and keywords will work properly, though most will.
- Regex does not work with multi-line queries (Exuberant Ctags).

Current implementation can be seen [here](https://github.com/yooksi/eu4-EVE/issues/28).

***

### Province Triggered Modifiers

Province triggered modifier is a type of modifier that applies itself automatically to any province to which it was assigned to whenever it's predefined conditions are met. Province triggered modifier scripts need to be placed in   `common/province_triggered_modifiers` directory in order for them to work.

Before the modifier can affect a province it has to be added to it:

- To add the modifier to a province call `add_province_triggered_modifier` from province scope which will add the designated province triggered modifier to a province for an infinite duration of time. 

- To remove the modifier from a province call `remove_province_triggered_modifier` from province scope. 

Once the modifier has been added to the province it will behave in the following way:

- Visibility depends on whether `potential` conditions are met.
- Modifiers being active depends on whether `potential`  and `trigger` conditions are met.
- `on_activation` block will be called once every day as long as the modifier is active.