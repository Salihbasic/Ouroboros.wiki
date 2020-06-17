An Ouroboros user is any player with the permission `ouroboros.use`. This permission is the key to actually using the plugin.

When an Ouroboros user joins the server for the first time (since the installation of the plugin), they are added to the storage with a default amount of lives. The default amount of lives is defined by the `defaultLives` field in the `config.yml` file. It can be any natural number.

Every time an Ouroboros user dies, the following happens:
1. System checks if the Ouroboros user has their lives toggled off. If they do, it stops here, otherwise it moves to step 2.
2. System check how many lives the Ouroboros user has. If it is zero, it stops here, otherwise it moves to step 3.
3. System saves the inventory of Ouroboros user and clears all drops.
4. System checks if the Ouroboros user has the `ouroboros.keepxp` permission. If they do, it saves their XP as well.
5. System takes one life from the Ouroboros user.

Each Ouroboros user has a maximum lives number. It defines exactly how many lives they may have. Maximum lives are defined either by `defaultLives` field or `ouroboros.maxlives.#` permission, where `#` denotes any natural number. Higher numbers will override lower numbers. If an Ouroboros user attempts to get more lives than defined by their maximum lives, the system will stop them and send an error.