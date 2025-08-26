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

## Using Shared Depots

If you plan on releasing multiple games using Steam Web Wrap, you might want to reuse these depots as a 'shared depot'. 

The [Steamworks documentation](https://partner.steamgames.com/doc/store/application/depots#shared_content_depots) mentions that if you want the Steam client to keep only one copy of the content on the user's disk, you should reuse the same 'Install Folder' for all your games using this depot. This setting can be found under **Installation** -> **General Installation**:

<img width="603" alt="image" src="https://github.com/user-attachments/assets/546ba31a-bb48-4b61-b1af-553cceb95b17" />

You might also be able to change the name of your install folder later, but we decided to group all our games under the 'Pelican Party Games' folder from the start.

For you first Game, you can just follow the [Adding Depots in Steamworks instructions above](#adding-depots-in-steamworks). Then when the time comes to publish your second game:
1. Head over to the **SteamPipe** -> **Depots** tab again
1. Click the **Add Shared Depot** button
1. Type the name of your first game
1. Select one of the depots you created for your previous game.
1. Repeat the process for all architectures
1. Add at least one (non-shared) depot, you can use any name or settings, as it can be removed later.
1. Don't forget to click **Save**.

<img width="1313" alt="image" src="https://github.com/user-attachments/assets/e8650f63-cfca-42bf-b610-5b83db8d36a1" />

> [!NOTE]
> We'll fix the red warnings later in the [Adding the Depots to Your Packages section below](#adding-the-depots-to-your-packages).
>
> If you are making changes to this section, note that the red warning are always visible, but they should disappear once you click Save.

> [!NOTE]  
> You need at least one (non-shared) depot which is unique for every game. Without this, you'll run into issues while trying to complete the 'Your Game Build' checklist. Specifically the 'At Least One Build Configured' item will contain a note saying 'You need to have a build set as the default public build in the builds tab of the Steamworks settings'. Unfortunately, this tab will be missing a lot of the UI required to configure the default public build.
> <img width="325" alt="image" src="https://github.com/user-attachments/assets/decbaebe-4ec3-4707-aac5-e035a0772341" />
>
> To solve this, you can create a (non-shared) depot for your second game. Then in **SteamPipe** -> **Builds**, simply upload an empty zip for this depot. Instructions for this are similar to the [Uploading Steam Web Wrap](#uploading-steam-web-wrap) instructions. Don't forget to set the 'Set build live for branch' dropdown to 'default', as this is what completes the checklist item.
> 
> If you forgot to do this, you can still do this under the **Builds** tab. Set the `-- Select an app branch --` dropdown to 'default', click **Preview Change** and click the **Set Build Live Now** button.
> 
> It seems like this step purely exists to satisfy this checklist, since the Steam client appears to launch games without non-shared depots just fine. Heck, it seems like you can even delete the depot you just created without getting the checklist item unchecked again.
>
> When you are about to release the game to the public, you'll run into a similar issue. This can also be resolved by adding a temporary depot.

## Adding the Depots to Your Packages

The depots you just configured are just that, a configuration. But we still need to tell Steam who should have access to these depots.

Head over to your **App Admin page** -> **View Associated Items** and click **All Associated Packages, DLC, Demos And Tools**

<img width="861" alt="image" src="https://github.com/user-attachments/assets/26d20086-b544-44f0-8f4c-8b9e53b4c250" />

Click on the title of your package:

<img width="541" alt="image" src="https://github.com/user-attachments/assets/acfed819-f061-4ad8-b4c6-71622e188a2c" />

Then click the **Add/Remove Depots** button and make sure the two depots you just created are checked:

<img width="454" alt="image" src="https://github.com/user-attachments/assets/e0c9d5c3-ce21-4260-9155-ddfdcc0c53e4" />

> [!NOTE]
> This screen only lists depots which have been configured for your app. If this is your second game and you are making use of shared depots, you'll have to complete the steps in [Using Shared Depots](#using-shared-depots) first.

And finally do the same for your development and beta packages:

<img width="485" alt="image" src="https://github.com/user-attachments/assets/cce9f957-ab43-4bc6-949a-65824941aac6" />

## Adding Steamworks Common Redistributables

Now head over to **Installation** -> **Redistributables** and make sure to check **2022**.
 
<img width="390" height="255" alt="image" src="https://github.com/user-attachments/assets/a60a798e-03ee-4558-863e-b65cac2164b9" />

> [!CAUTION]
> This option can be easy to miss. If you don't check this box, the game will likely start just fine for you, as you might already have Visual C++ Redistributables installed through other games. But new players or users with a fresh Windows installation will likely see an error when trying to launch your game.

## Configuring Launch Options

Finally, Steam has to know which executable to launch and its command line flags. On the same page (under **Installation** -> **General Installation**) you can add the following two launch options:

<img width="995" alt="image" src="https://github.com/user-attachments/assets/716dc825-7bba-45ee-b322-81fc31cb1c38" />

Make sure to point the `--url=` argument to your page.

## Publishing Your Configuration

Now let's publish the changes we have made so far. Doing this will not release the game, only its configuration, which is needed for the next step.

1. Head over to the **Publish** tab
1. Now submit your changes using the **Prepare for Publishing** button, followed by the **Publish to Steam** button.
1. Then enter 'STEAMWORKS' in the small text field.
1. And finally click **Really Publish**.

<img width="1357" alt="image" src="https://github.com/user-attachments/assets/4b3ed935-6b71-436c-aac6-4168339beb69" />

## Uploading Steam Web Wrap

Download the Linux and Windows build from the [releases page](https://github.com/Pelican-Party/steam-web-wrap/releases). And head over to **SteamPipe** -> **Builds** again.

Since Steam Web Wrap is under the 2GB upload limit, you can upload it through the web interface. Click the 'here' link on the Builds page:

<img width="553" alt="image" src="https://github.com/user-attachments/assets/be5cde8a-8f5e-47f9-8476-9f07806c6958" />

> [!WARNING]
> If you get an unhelpful error message while uploading, it is probably because you haven't published your new configuration for your depots yet.
> Check [Publishing Your Configuration](#publishing-your-configuration) for instructions.

Upload the two builds and optionally leave a note (such as the build version).
Make sure to also set it live for the 'default' branch (if you want the changes to be available immediately) and then hit **Commit**.

<img width="959" alt="image" src="https://github.com/user-attachments/assets/569cd32a-a46d-4174-9d8d-ed45ff118ed6" />

Once this is done you should be able to download the game from the Steam client using an account which is in the "Everyone" group in your Steamworks partner accounts.