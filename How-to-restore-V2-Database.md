# Purpose
This guide is how to restore your V2 database from before you upgraded to V3. You will lose any changes since the upgrade. This process is really only intended for when the migration fails or for some other critical reason.

# Guide

1. Make sure PlayerTrack is disabled or your game is off. 

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/c3a98b32-98ac-48db-a735-58a99e18cbcc)

2. Open File Explorer.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/e2d6a2b7-c391-44ee-a1f2-b74a11219a2a)

3. Navigate to `%appdata%\XIVLauncher\pluginConfigs\PlayerTrack`

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/2e8e3e1b-c7ce-4287-90f7-5bf8861af7fc)

4. Create a new directory called "temp". Move any folders/files in here EXCEPT `backup`.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/c38173b5-8bb6-48e0-bef2-f042d684829e)

5. Create a new directory called "data".

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/58d986cf-220f-4d18-8ac4-ce1510755990)

6. Open the `backups` directory.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/93c92c7a-ae2e-41e4-b053-f2483d285399)

7. Open the `UPGRADE_V2_FINAL` backup.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/0c8e602c-5e03-4d26-9c45-de8706a7cdb5)

8. Select the files and click on copy.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/af2e7a7a-109a-44cf-ae16-26658e6706ec)

9. Navigate back to the `PlayerTrack` directory with your `backups` folder.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/a8978c7e-3caf-414d-bda1-5e5a71aeaf9f)

10. Right-click and paste the copied files into the folder. (On Win11, you might need to click `Show More Options`).

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/9bee96ad-92fd-48f3-afdc-d68e59f3b68e)

11. Rename `litedb` to `data`.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/8024c7be-f910-4872-adca-cdb7563bc059)

12. Move the `data.db` to the new `data` directory that you made before.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/047b33f1-3fa8-44d6-bf14-99bfc571976b)

13. Move the `PlayerTrack.json` to the `pluginConfigs` directory. (you might be asked to overwrite, you can click OK).

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/0d5b8e8b-b850-4e59-a880-3e5585e44490)

14. All done! Once your PlayerTrack is working normally again, you can delete the "temp" folder we created before. It's just there to be safe.

![image](https://github.com/kalilistic/PlayerTrack/assets/35899782/908896a1-3be8-4cea-83dc-656eeb751fb8)

