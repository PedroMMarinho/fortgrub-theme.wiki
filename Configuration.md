# Fort Grub Configuration & Generation Guide

Before copying the theme to your boot directory, you need to generate your specific layout and assets. There is a Makefile to make this process as easy as possible.
## Prerequisites

To run the generation scripts, you will need **Python 3** installed on your system, along with a couple of specific Python packages used for image processing. You will also need either **fastfetch** or **neofetch** installed on your system so the script can grab your system info.

You can install the required Python packages using pip by running this command in your terminal: `pip install pillow cairosvg`

_(Note: You can use a Python `venv` for this, it's really up to you!)_

# Generating the Theme

The scripts will need root permissions as the script will need to read from your `grub.cfg` file to extract the system's boot entries.

Open your terminal, make sure you are in the root folder of the `fortgrub-theme` repository, and use the following commands:

- **`make setup`** Run this first. It initializes the environment and prepares everything the script needs to build your Fortnite GRUB theme.
    
- **`make generate`** Run this after your setup is complete and your configuration files are ready. This command processes your settings and generates the final images, and layout for GRUB.
## Understanding the Setup Process

When running `make setup`:
### 1. Verify Your Boot Entries

Check for the file `entries.json` located inside the `scripts/jsons/` folder. This file contains the exact boot entries the script managed to parse from your system. Take a quick look to ensure all your OS options are there.

### 2. Set Your Global Defaults

Every boot entry needs some baseline Fortnite stats. These defaults are pulled from the `entries-default.json` file, also located in the `scripts/jsons/` folder.

If you want every single boot entry to share a specific attribute you can change it here. Here is a breakdown of what each value means:

| **JSON Key**         | **Description**                                | **Value Range**                               |
| -------------------- | ---------------------------------------------- | --------------------------------------------- |
| **level**            | The account level displayed on the boot entry. | Integer (any)                                 |
| **xp-progress**      | The percentage of the XP bar filled.           | Float (0 - 100)                               |
| **banner.color**     | The background color of the player banner.     | String (check `assets/banners/pallet` folder) |
| **banner.icon**      | The icon image file used inside the banner.    | String (check `assets/banners/icons` folder)  |
| **battlepass.tier**  | The current Battle Pass tier level.            | Integer (any)                                 |
| **battlepass.stars** | The number of current Battle Stars displayed.  | Integer (0 - 9)                               |
### 3. Customize Individual Entries

The setup command generates `config.json` directly inside the `scripts/` folder.
This will be the main file where your configuration will be stored, and where you should **apply all your wanted changes.** 

This file includes the following entries:

#### Global Visual Settings

These settings control the overall look of the menu, outside of the individual boot options.

| **JSON Key**              | **Description**                                                                                          | **Value Range**                            |
| ------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| **vbucks**                | The amount of V-Bucks displayed in the top right corner. (Extracted number of packages from your system) | Integer (any)                              |
| **background**            | The main background image file to use.                                                                   | String (check `assets/backgrounds` folder) |
| **progress-bar-emoticon** | The small icon displayed during the timeout progress bar.                                                | String (check `assets/emoticons` folder)   |
| **season**                | The Fortnite season number displayed.                                                                    | String (any) (e.g "3")                     |
#### Missions

You can completely customize the text and rewards for the "Battle Pass" and "Daily" challenges shown on the screen.

| **JSON Key**      | **Description**                                           | **Value Range** |
| ----------------- | --------------------------------------------------------- | --------------- |
| **description**   | The text of the challenge or mission.                     | String (any)    |
| **current-stars** | How many times you have completed the action so far.      | Integer (any)   |
| **total-stars**   | The total amount needed to finish the mission.            | Integer (any)   |
| **star-reward**   | How many Battle Stars the mission grants upon completion. | Integer (any)   |
| **xp-reward**     | _(Dailies only)_ How much XP the mission grants.          | Integer (any)   |
#### Boot Entries

The `entries` array lists all the operating systems and menus your GRUB found. You can rename them and override the default Fortnite stats here.

| **JSON Key**            | **Description**                                                                               | **Notes**                                                                                                                                                                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **name**                | The actual text displayed on the GRUB menu for this OS.                                       | You can safely change this, even if in your grub.cfg is different. If you run `make setup` this will use the name of the grub.cfg entry.                                                                                                      |
| **type**                | Whether this is a direct boot option (`menuentry`) or a folder with more options (`submenu`). | DO NOT CHANGE. This is for script only porpuses                                                                                                                                                                                               |
| **class**               | The categories that determine the icon of the entry.                                          | Checks in order if there is inside the `assets/icons` folder the class of the distro. e.g., `["arch", "os"]` loads the Arch Linux icon. (These classes are parsed from grub.cfg). You can safely change this, just make sure the icon exists. |
| **level, banner, etc.** | The specific Fortnite stats for this entry.                                                   | These override what is in `entries-default.json`.                                                                                                                                                                                             |
| **children**            | If the type is `submenu`, the nested entries go here.                                         | Formatted exactly like normal entries.                                                                                                                                                                                                        |
### 4. Generate Your Theme!

Once you are happy with all your changes in `scripts/config.json`, it is time to build the theme.

Make sure you are in the root folder of the repository and run this command in your terminal: `make generate`

This will take all your customized entries, backgrounds, and missions, and compile them into the final `/fortgrub` folder.

**⚠️ IMPORTANT NOTE:** Do not run `make setup` again unless you want to start from scratch! Running `make setup` will **overwrite and reset** your `config.json` back to the default extracted entries.

If you want to keep tweaking your theme (like changing a level or trying a new background), just edit `config.json` again and run `make generate`. You can run `make generate` as many times as you need!

Once generation is complete, simply follow the **[Installation Instructions](https://github.com/PedroMMarinho/fortgrub-theme?tab=readme-ov-file#manually)** on the main README to copy the folder to your boot directory.