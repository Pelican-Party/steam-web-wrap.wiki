Steam Web Wrap builds can be uploaded directly to steam without any modifications. All the files of your game can be hosted online and the `--url=` parameter can be provided via Steamworks settings. Users are not able to see this url in the Steam UI. It can still be obtained through other means though, so you should not expect the url to remain secret.

This is not a comprehensive guide on how to publish to steam. You can find more info on how to get started on [the Steamworks documentation pages](https://partner.steamgames.com/doc/gettingstarted).

Most of the settings related to Steam Web Wrap are located under the **Edit Steamworks Settings** button:

<img width="602" alt="image" src="https://github.com/user-attachments/assets/3a6c3b34-8725-4959-883b-09d270b6ec95" />

Or you can also click the **Steamworks Admin** link in the list of your games:

<img width="954" alt="image" src="https://github.com/user-attachments/assets/979d06fd-0300-4696-9703-56c848e24a5b" />


## Adding Depots in Steamworks

The first step is to create two depots for your game. Head over to the **SteamPipe** -> **Depots** tab:

<img width="234" alt="image" src="https://github.com/user-attachments/assets/733b3abf-2e4f-42f6-95a3-d0657820a726" />

Click the **Add New Depot** button and configure them like so:

<img width="450" alt="image" src="https://github.com/user-attachments/assets/87d57e52-beb5-4760-9ba5-686e3d3654a0" />

Finally, don't forget to click **Save** afterwards!

<img width="547" alt="image" src="https://github.com/user-attachments/assets/c5d9fc8a-7906-48d8-898e-51739ecc06d9" />

# Granting

Head over to your **App Admin page** -> **View Associated Items** and click **All Associated Packages, DLC, Demos And Tools**

<img width="861" alt="image" src="https://github.com/user-attachments/assets/26d20086-b544-44f0-8f4c-8b9e53b4c250" />

Click on the title of your package:

<img width="541" alt="image" src="https://github.com/user-attachments/assets/acfed819-f061-4ad8-b4c6-71622e188a2c" />

Then click the **Add/Remove Depots** button and make sure the two depots you just created are checked:

<img width="454" alt="image" src="https://github.com/user-attachments/assets/e0c9d5c3-ce21-4260-9155-ddfdcc0c53e4" />

And finally do the same for your development and beta packages:

<img width="485" alt="image" src="https://github.com/user-attachments/assets/cce9f957-ab43-4bc6-949a-65824941aac6" />

# Using Shared Depots

If you plan on releasing multiple games using Steam Web Wrap, you might want to reuse these depots as a 'shared depot'. 

The [Steamworks documentation](https://partner.steamgames.com/doc/store/application/depots#shared_content_depots) mentions that if you want the Steam client to keep only one copy of the content on the user's disk, you should reuse the same 'Install Folder' for all your games using this depot. This setting can be found under **Installation** -> **General Installation**:

<img width="603" alt="image" src="https://github.com/user-attachments/assets/546ba31a-bb48-4b61-b1af-553cceb95b17" />

You might also be able to change the name of your install folder later, but we decided to group all our games under the 'Pelican Party Games' folder from the start.