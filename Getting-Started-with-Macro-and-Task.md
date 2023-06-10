⚠️ The macro system is in **beta**, expect frequent and breaking changes!

Last updated for: v0.5.0-beta.1

# What is a macro?

A macro is a javascript or typescript module that can be run by Lodestone Core dynamically.

# What is a task?

A task is a running instance of a macro.

In simpler terms:

Macro = an executable
Task = a process

# Why?

The macro system allows you to extend the functionality of Lodestone at runtime. It's a very powerful plugin system for Lodestone.

# Getting started with writing your first task.

## Setup

1. Macros are executed in a modified [Deno](https://deno.com/runtime) runtime, so it is recommended that follow their [environment setup](https://deno.com/manual@v1.34.2/getting_started/setup_your_environment#set-up-your-environment).

Note that this is not strictly necessary, but will provide you with a better developer experience.

2. Download [Lodestone CLI](https://github.com/Lodestone-Team/lodestone_cli).

List out all the versions with 
```lodestone_cli --list-verions`, and install the latest with `lodestone

## via `prelaunch.ts`


