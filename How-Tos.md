# Where does Lodestone store its data?

Lodestone checks for the existence of an environmental variable `LODESTONE_PATH` upon startup. If said env var exists it will use that path. If not, it will default to your home directory.

On *nix: `~/.lodestone`

On Windows: `%userprofile%/.lodestone`

# How do I change where Lodestone stores all its data?

Lodestone checks for the existence of an environmental variable `LODESTONE_PATH` upon startup. If said env var is found it will create that directory and use that as the storage location. If the env var is not found it will default to `.lodestone` directory under the user's home directory.

If you are on *nix:
`export LODESTONE_PATH=[replace this with your desired path]`

If you are on Windows:

search for "env" in your search bar, open "Edit environmental variables for your account"

![image](https://user-images.githubusercontent.com/47200772/225117184-4ce14894-4934-4252-9385-5ed12894ea58.png)

Click on "new"

![image](https://user-images.githubusercontent.com/47200772/225117764-3dac6a7a-6450-402d-9154-666638e5cc29.png)

Put `LODESTONE_PATH` as the name, and the absolute path to your directory as the value

![image](https://user-images.githubusercontent.com/47200772/225117633-236094ef-6c9a-4abc-ba46-023fc493f3d0.png)



