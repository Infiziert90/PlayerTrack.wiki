# Purpose
This guide is how to restore your V2 database from before you upgraded to V3. You will lose any changes since the upgrade. This process is really only intended for when the migration fails or for some other critical reason.

# Guide

1. Make sure PlayerTrack is disabled or your game is off. 

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/c3a98b32-98ac-48db-a735-58a99e18cbcc)

2. Open File Explorer.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/e2d6a2b7-c391-44ee-a1f2-b74a11219a2a)

3. Navigate to `%appdata%\XIVLauncher\pluginConfigs\PlayerTrack`

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/2e8e3e1b-c7ce-4287-90f7-5bf8861af7fc)

4. Move any folders/files in here to another safe location of your choosing (e.g. your desktop).

5. Create a new directory called "data".

6. Open the backups directory in `%appdata%\XIVLauncher\playerTrackBackups`

7. Open the `UPGRADE_V2_FINAL` backup.

8. Select the files and click on copy.

9. Navigate back to the `PlayerTrack` directory folder from before.

10. Right-click and paste the copied files into the folder. (On Win11, you might need to click `Show More Options`).

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/9bee96ad-92fd-48f3-afdc-d68e59f3b68e)

11. Rename `litedb` to `data`.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/8024c7be-f910-4872-adca-cdb7563bc059)

12. Move the `data.db` to the new `data` directory that you made before.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/047b33f1-3fa8-44d6-bf14-99bfc571976b)

13. Move the `PlayerTrack.json` to the `pluginConfigs` directory. (you might be asked to overwrite, you can click OK).

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/0d5b8e8b-b850-4e59-a880-3e5585e44490)

14. All done! You can now load your game and it will attempt to migrate.

