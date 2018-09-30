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

### Event AI
When deciding which event option to choose the AI will use factors defined in `ai_chance` event block. The first factor defined sets the base chance value that is further modified by following factors in `modifier` blocks. These modifiers are multipliers that are **directly** applied to base chance value. This means that an option will never be chosen by AI if at least one respected modifier factor has a null value.