# Serpentine

Welcome to the Serpentine wiki!

If your here your probably a developer wanting to (maybe?) add Serpentine to your mod or some person wanting to add it to their modpack.

# For Normal Users

## What Serpentine Does

Serpentine is a small helper mod that gives other mods a better place to store and edit their settings. That’s it. It doesn’t add mobs or blocks or change gameplay on its own, just smoother menus and cleaner options.

If a mod uses Serpentine, you’ll see a simple, neat configuration screen that feels the same across all mods.

## Why You Might Like It

- Everything updates instantly in-game

- The layout is clean and easy on the eyes

- You can scroll through lots of settings without getting lost

- Nothing reloads or restarts unless absolutely necessary or the mod doesn't support live reloading

## How To Open a Config Screen

Most of the time, you can easily just go into your options and press the "serpentine" labelled button, 

but sometimes you'll need to go into your installation folder, then into configs and select the mod's scnf file (it is a pretty easy format to understand)

## Understanding the Buttons and Fields

Serpentine tries to make things self-explanatory:

Boolean (true/false) options get a pair of buttons

Integers (whole numbers) get a slider

Texts and Floats (decimal numbers) can be typed in a text field

The “Apply” button commits your changes and closes the screen

The “Cancel” button takes you back without saving

Serpentine’s goal is to make configuration something you don’t have to think too hard about.

# For developers

## What Serpentine offers

Serpentine is just a small configuration toolkit, you make a class and give it some expects and it handles:

- Your mod's own Configuration Screen
- Loading values (saving them is kind of manual but just copy and paste the Save function from the example config and you'll be fine)
- Providing clean and easy-to-read widgets

## Basic workflow

1. Create a Config class that extends the Config class given by Serpentine:

    ``import penguin.serpentine.core.Config;``

    ``public class MyConfig extends Config {}``

2. Make that Config class override the expected class:

    ``@override``

    ``public void expected() {} // inside here, put for example: this.expect("key", default_value, SyncSide.SIDE)``

3. Register your config inside your ModInitializer:

    ``Serpentine.register(MyConfig)``

4. Done!

5. Use the [example config](https://raw.githubusercontent.com/programming-artist-py/serpentine/refs/heads/master/src/main/java/penguin/serpentine/core/example/ExampleConfig.java) for a better understanding of the basics on making a Config class


To get your loaded values just do:

    MyConfig CONFIG = Serpentine.get(MOD_ID, MyConfig.class)

then CONFIG.variable for the loaded value