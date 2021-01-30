### Server Setup

Both Vanilla clients _and_ Forge clients (**with TerraForged installed**) will be able to join the server (unless you have other mods that add blocks and other content).

**Prerequisites:**
- Firstly you'll need a working Forge server [installation](https://minecraft.gamepedia.com/Tutorials/Setting_up_a_Minecraft_Forge_server)
- You'll need to add the TerraForged mod jar to your server's mods folder
- You'll need to have run the server at least once to generate the `server.properties` file

**Steps:**
1. Set `level-type=terraforged` in your `server.properties` file
2. Either delete or rename any existing world folders in your server directory
3. Start your Forge server