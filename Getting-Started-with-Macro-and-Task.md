⚠️ The macro system is in **beta**, expect frequent and breaking changes!

Last updated for: v0.5.0-beta.1

# What is a macro?

A macro is a TypeScript module that can be run by Lodestone Core dynamically. In other words, a macro is a plugin for Lodestone. (We don't use the word plugin because it's used in the context of Minecraft)

# What is a task?

A task is a running instance of a macro.

In simpler terms:

Macro = an executable

Task = a process

# Why?

The macro system allows you to extend the functionality of Lodestone. You can write a macro that does anything from backing up your world to automatically restarting your instance to a discord bot that allows you to control your instance.

# Getting started with writing your first task.

## Setup

1. Macros are executed in a modified [Deno](https://deno.com/runtime) runtime, so it is recommended that you follow their [environment setup](https://deno.com/manual@v1.34.2/getting_started/setup_your_environment#set-up-your-environment).

Note that this is not strictly necessary, but will provide you with a better developer experience.

2. Download [Lodestone CLI](https://github.com/Lodestone-Team/lodestone_cli).

List out all the versions with 
```bash
lodestone_cli --list-verions
```
and install the latest version with 

```bash
lodestone_cli -v v0.5.0-beta.1
```

## Writing your first `prelaunch.ts`

Create an instance with `prelaunch.ts` at the root of the instance.

This macro will be executed before the instance is launched.


![macro_tutorial_1](https://github.com/Lodestone-Team/lodestone/assets/47200772/738b6790-005b-4a72-93b7-7b79110f5819)


Paste in the following code:

```ts

import { emitConsoleOut } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/events/events.ts";

console.log("Start macro");

emitConsoleOut("Hello world!");

console.log("End macro");
```

Start the instance, you should see "Hello World!" being printed in the console.

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/8a422b62-1eb4-4dfa-9f78-5cfe0886b61d)


If you inspect the terminal Lodestone CLI is running in, you should see "Start macro" and "End macro" in between the other logs

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/07b135b2-b919-4d78-ad19-2fac29d52761)

## Dissecting what's going on

- We first imported a library via a URL. This is a feature of Deno, which allows you to import modules from anywhere on the internet. In this case, we are importing a library that allows us to interact with Lodestone
- We use the Deno built in `console.log` function to print something to the stdout of the *program*, which is different from the instance's console
- Each task is executed under the context of an instance, so we emitted an event on behalf of the instance, which acts as if the instance had a new console output (⚠️ it's not always recommended to emit console output in a macro, as it can be confusing to the user)

## A more complex macro : automatic backups

One of a commonly requested feature is to have automatic backups. Let's write a macro that does that.

```ts
import { format } from "https://deno.land/std@0.177.1/datetime/format.ts";
import { copy } from "https://deno.land/std@0.191.0/fs/copy.ts";
import { sleep } from "https://deno.land/x/sleep/mod.ts";
import { detach, emitConsoleOut } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/events/events.ts";
import { getInstancePath, getInstanceState } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/instance_control/instance_control.ts";

const delaySec = 60 * 60;

const instancePath = await getInstancePath();
const backupFolder = `${instancePath}/backups`;

while (true) {
    emitConsoleOut("[Backup Macro] Backing up world...");
    if (await getInstanceState() == "Stopped") {
        emitConsoleOut("[Backup Macro] Instance stopped, exiting...");
        break;
    }

    const now = new Date();
    const now_str = format(now, "yy-MM-dd_HH");
    try {
        await copy(`${instancePath}/world`, `${backupFolder}/backup_${now_str}`);
    } catch (e) {
        console.log(e)
    }

    await sleep(delaySec);
}
```

A quick rundown of what's going on:

- We get the instance path of the instance we are running in
- In each iteration of the loop, we check if the instance is stopped, if it is, we exit the macro
- We then copy the world folder to a backup folder

Seems simple enough, let's try it out by starting the instance.

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/f2162df5-8c62-471b-92ba-440e70a01f99)

Hmm, it looks like our instance hanged while starting up.

It shouldn't be a surprise, since we are running an infinite loop in the prelaunch macro. The instance will not be able to start up until the macro is finished.

But what if we wish to run a macro that runs forever? We can use the `detach` function to detach the macro from the instance.

```ts
import { format } from "https://deno.land/std@0.177.1/datetime/format.ts";
import { copy } from "https://deno.land/std@0.191.0/fs/copy.ts";
import { sleep } from "https://deno.land/x/sleep/mod.ts";
import { detach, emitConsoleOut } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/events/events.ts";
import { getInstancePath, getInstanceState } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/instance_control/instance_control.ts";

const delaySec = 60 * 60;

const instancePath = await getInstancePath();
const backupFolder = `${instancePath}/backups`;

detach();

while (true) {
    emitConsoleOut("[Backup Macro] Backing up world...");
    if (await getInstanceState() == "Stopped") {
        emitConsoleOut("[Backup Macro] Instance stopped, exiting...");
        break;
    }

    const now = new Date();
    const now_str = format(now, "yy-MM-dd_HH");
    try {
        await copy(`${instancePath}/world`, `${backupFolder}/backup_${now_str}`);
    } catch (e) {
        console.log(e)
    }

    await sleep(delaySec);
}
```

We should see the instance starting up successfully now, we should also see a backup folder with our backups being created in the instance folder.

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/6c7d8a62-e951-47cb-a0ed-bba6baa0fb84)

## React to events

In the previous example, we manually polled the instance state to check if the instance is stopped. We can also react to events emitted by the instance.

```ts
import { detach, nextInstanceStateChange, emitConsoleOut } from "https://raw.githubusercontent.com/Lodestone-Team/lodestone_core/dev/src/deno_ops/events/events.ts";

detach();

while (true) {
    const state = await nextInstanceStateChange();
    emitConsoleOut(`[Test Macro] Instance state changed to ${state}`);
}
```

If you check your instance console, you should see the macro printing out the instance state whenever it changes.

![image](https://github.com/Lodestone-Team/lodestone/assets/47200772/ca07fba2-ad45-4b8b-802b-67d4e9d96afb)

You can imagine the possibilities of what you can do with this. For example, you can write a macro that is also a discord bot that notifies you when your instance is stopped, or to react to a player joining your server and send them a welcome message.