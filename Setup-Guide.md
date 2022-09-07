## Install iDempiere
BandaGo is built on top of [iDempiere](http://www.idempiere.org/) by developing plugins that provide specific functionality. In order to get BandaGo running you need to install iDempiere. Please follow these instructions:
1. [Install prerequisites](http://wiki.idempiere.org/en/Install_Prerequisites)
2. ​Install the iDempiere code from the [Banda Health iDempiere repository](https://github.com/banda-health/idempiere) using the `master` branch.
3. [Set up Eclipse](https://wiki.idempiere.org/en/Setting_up_Eclipse)
4. [Import your DB Seed](https://wiki.idempiere.org/en/Importing_DB_Seed_Manually)
5. [Install iDempiere from Eclipse](https://wiki.idempiere.org/en/Configuring_iDempiere_within_Eclipse)

After iDempiere has been installed successfully on your system, you can proceed to set up the BandaGo plugins.

### Notes about the iDempiere Installation Guide/Troubleshooting
1. After you've completed the setup, if several plugins are still showing with errors, you might need to right click on the plugin and go to Maven > Update Project... (this is needed because Eclipse doesn't automatically sync what it has in Maven with what's on the file system).
2. Ensure you've installed iDempiere in a place where the absolute file system path doesn't have a space in the name.
    1. BAD: `~/Banda Health/idempiere`
    2. GOOD: `~/Banda-Health/idempiere`

### Running on Windows
If you're running on Windows, reach out to Kevin on the run configuration you need.

## Apply DB Migrations
1. Download our migrations from the [Banda Health migrations repository](https://github.com/banda-health/idemp-migration) and copy the folders into your `[IDEMPIERE_HOME]/migration` directory.
2. Follow the [tutorial here](https://wiki.idempiere.org/en/Applying_additional_Migration_Scripts). If that doesn't work, proceed backwards in the tutorial steps until you can get things working and progress forward.

## Ensure Data Imports are available
1. ​From the downloaded code for the plugins, you'll notice a `data` directory. Copy this directory to your `[IDEMPIERE_HOME]` directory.

## Install the BandaGo plugins
1. Download our current plugins from this repository and build them (see the [README.md](https://github.com/banda-health/idemp-plugins#readme)).

2. Add your plugins to your iDempiere installation through Eclipse by following [this tutorial](https://wiki.idempiere.org/en/Developing_plug-ins_without_affecting_the_trunk).

3. Next, open your `server.product` run configuration in Eclipse, navigate to the "Plug-ins" tab and ensure you have the following things selected (not the start level and auto-start columns).
![image](https://user-images.githubusercontent.com/1461567/188915105-68c5f403-7760-4944-81d5-3f3ba13da47b.png)

4. You'll also need to add Chuck's plugin:
![image](https://user-images.githubusercontent.com/1461567/188915178-7449b286-0e48-481d-9782-32cbcd94c9a8.png)
5. Click "Apply" (but don't run yet).

## Install the BandaGo 2-packs
The 2-packs are also found in the [Banda Health migrations repository](https://github.com/banda-health/idemp-migration). If you've copied them over as mentioned above in applying DB migrations, they'll automatically run a little while after you next start iDempiere.

## Creating a new Client
1. Log in as `SuperUser` (password `System`) and select the "System" client.
2. In the search bar in the top left, search for the "Initial Banda Client Setup Process".
![image](https://user-images.githubusercontent.com/1461567/188915238-536eeb94-3105-40e3-8782-7f9d03d5f6a4.png)

3. Enter the client name "Banda Health" and hit "OK" at the bottom.
4. Now you can log out and log back in to see your new client available. You can use this when using the new UI (React app).