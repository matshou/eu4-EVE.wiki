><p align="justify">This page is a list of my personal observations while working with Paradox's scripting language and developing EVE. It's primary purpose is to serve as a reminder about both present and past issues and solutions, but I am happy if anyone else finds this useful for their own projects.</p>

### Null Variables
I've recently discovered that when saving game, variables that hold a value of **0** will not get written inside a save file. Not only will their values not get saved, but their names as well.

At first this sounds bad, but is actually good news, as we don't have to worry so much about declaring temporary local variables knowing they will essentially be erased and cease to exist on next load. However it also means that permanent custom variables that hold null values need to be manually re-declared on every load.

Undeclared variables will **not** display in GUI and cannot be used in log print commands. 

Upon changing an undeclared variable by either adding, subtracting, dividing or multiplying it will behave like it was declared with a null value and comply with the operation. It will also exhibit the same behavior when compared with other variables and values. 

The conclusion here is that this will only affect GUI values and log print commands. If you're not using these elements then you shouldn't worry about it, otherwise remember to re-initialize variables used in these situations on every game load.

* [Link to the issue](https://github.com/yooksi/eu4-EVE/issues/15)
* [Example solution](https://github.com/yooksi/eu4-EVE/commit/f467a5f7413de65c2738698df7a15b9b0df1edab)
