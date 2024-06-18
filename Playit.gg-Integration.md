Note: Lodestone is in no way related to, sponsored by, endorsed by, or endorsing playit.gg. We simply took their open-source client and integrated it into Lodestone Core.

# What is playit.gg

From their website: playit.gg is a global proxy that allows anyone to host a server without port forwarding.

It means that, when using Lodestone, you can create playit.gg tunnels for your friends to connect without port forwarding!

# Using playit.gg Integration

Make sure you are on Lodestone Core version `0.5.0-beta.4`, and using dashboard on `dev.lodestone.cc`.

For those that are self-hosting and building from source, the latest on `dev` branch will do.

Make sure to enable playit.gg integration in the setting: 

<img width="1647" alt="image" src="https://github.com/Lodestone-Team/lodestone/assets/47200772/d46a366c-4b4c-4cbc-b8ac-3d377c8e09c3">


You should see the playit.gg button on the sidebar:

<img width="1532" alt="image" src="https://github.com/Lodestone-Team/lodestone/assets/47200772/489859ac-c789-4378-9bca-3d32e3e1b2c7">


Clicking on the button will prompt you to set up playit.gg

<img width="1532" alt="image" src="https://github.com/Lodestone-Team/lodestone/assets/47200772/375b6f75-739e-4698-bc62-4973cf30b158">


Click on `Generate Link`, and follow the link to setup on playit.gg's website.

Make sure to login if you haven't, or create a new account (guest account works fine too)

When prompted if you would like to add an new agent, click continue.

<img width="1532" alt="image" src="https://github.com/Lodestone-Team/lodestone/assets/47200772/a72637af-8c64-4127-8daf-f43706a7811c">


After some setting up from playit's side, you should be brought to playit's dashboard. 

Create a new tunnel, make sure the port matches the server's port.

<img width="1532" alt="image" src="https://github.com/Lodestone-Team/lodestone/assets/47200772/2ee1d110-c0b5-425f-a868-8f7421e4abda">


Returning to Lodestone's dashboard, make sure to turn on playit.gg's tunnel, and you should see your newly created tunnel!

<img width="1532" alt="image" src="https://github.com/Lodestone-Team/lodestone/assets/47200772/2f880d9a-545f-4ada-8675-148935c121f9">

# Troubleshoot

Try deleting `LODESONTE_PATH/playit.toml` and restart Lodestone Core.
