# How to .......

## Change the names and classes of the boot entries:

- If you want to change the name of the boot entries, and make it permanent, what you can do is use a custom file with all the menu entries, and change their name.

What I've done is:

- Go to where your `grub.cfg` file is located and check all the menu entries you have.

- **Copy** all the entries you want to **edit** and put them into the file `40_custom` located in `/etc/grub.d/`. If that file does not exist create a new executable that will be loaded into the `grub.cfg`. **Be sure to copy them correctly**, if not you might break your boot system.

- After that, you should disable the files that are generating the entries so you don't get **duplicates**.

- My arch entry starts like this: `menuentry 'Arch Linux' --class arch fortgrub1`. **'Arch Linux'** is the name of the entry, you can change that to whatever you'd like. The **class** is dictates which icon will be used, you can add as many as you like (grub will fallback to the one that exists in the folder `icons`). For this theme you need to insert the, e.g **fortgrub1** class, so you dont get a black screen for the entry you are selecting.

- Finally don't forget to regenerate the `grub.cfg` by running:

```bash

sudo grub-mkconfig -o /boot/grub/grub.cfg

```

## Set the console background
  
When in grub, pressing **'c'** opens the grub console. If you want that console to have a background you can specify `GRUB_BACKGROUND=<path>` in `/etc/defaults/grub`

```bash

# Create a backup of the file first

cp /etc/grub.d/00_header ./00_header.bak

# replace the elif in that line with an fi; if

sed --in-place -E 's/(.*)elif(.*"x\$GRUB_BACKGROUND" != x ] && [ -f "\$GRUB_BACKGROUND" ].*)/\1fi; if\2/' /etc/grub.d/00_header

```

Now you can set:

```

GRUB_BACKGROUND="/boot/grub/themes/fortgrub/terminal_background.png"

```

And don't forget to regenerate the `grub.cfg`.
## Update background and vbucks dynamically after every boot

The `update_theme.py` script updates the amount of packages currently installed and randomly chooses a file from the folder `backgrounds/` as the background image.

Put all backgrounds you want to randomly choose from in `./fortgrub/backgrounds/`. You can also add your own images :)

To have this `automatically` running you'll to do the following:

> For systemd
> 
- Edit `./fortgrub-update.service` to use `/boot/grub2/` if necessary.
- Copy .`/fortgrub-update.service` to `/etc/systemd/system`.
- Enable the service: `systemctl enable fortgrub-update.service`
- If for some reason it does not update after boot you can run `systemctl status fortgrub-update.service` and check for errors.