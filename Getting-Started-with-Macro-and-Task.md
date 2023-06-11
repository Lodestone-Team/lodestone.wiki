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
```bash
lodestone_cli --list-verions
```
and install the latest with 

```bash
lodestone_cli -v [YOUR VERSION HERE]
```

## via `prelaunch.ts`

Create an instance with prelaunch.ts at the root of the instance.

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/f1ae0a72-6f81-4d81-8ff2-05d90de5b2e9)

paste in the following code:

```ts
import { instanceUUID } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/prelude/prelude.ts";

import { emitConsoleOut } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/events/events.ts";

console.log("Start macro");

emitConsoleOut("Hello world!", "", instanceUUID()!);

console.log("End macro");
```

Start the instance, you should see "Hello World!" being printed in the console.

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/8a422b62-1eb4-4dfa-9f78-5cfe0886b61d)


If you inspect the terminal Lodestone CLI is running, you should see "Start macro" and "End macro" in between the other logs

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/07b135b2-b919-4d78-ad19-2fac29d52761)
