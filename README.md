<p align="center"><img src="assets/icon-512.png" width="200" alt="Beige ROM Set icon"></p>

# Beige ROM Set

This is the ROM set for the **Beige** PC emulator: the firmware images Beige needs to emulate its machines and devices. That means motherboard BIOSes, video card BIOSes, disk controllers, network cards, sound cards, keyboard controllers, printers and more.

Beige won't offer a machine or device whose ROMs it can't find, so you need this set installed for Beige to be useful.

> [!NOTE]
> Some ROMs here are for machines and devices that are still in development, or for machines that will be added in the future. If a ROM is in the set but its machine or device doesn't show up in Beige, that's probably why. It's not a sign that something is broken.

## No Roland ROMs

There are no Roland ROMs in this repository (MT-32, CM-32L, Sound Canvas and the rest), due to Roland being a greedy little bitch.

They may, however, be found in an **ARCHIVE**.

## Installing

Beige looks for a folder named `roms` in these places, in this order:

1. Next to the virtual machine you're running.
2. Next to the Beige executable.
3. Your per-user and system data folders:
   - **Windows:** `%LOCALAPPDATA%\Beige\roms` or `%PROGRAMDATA%\Beige\roms`
   - **Linux:** `~/.local/share/Beige/roms`, `/usr/local/share/Beige/roms` or `/usr/share/Beige/roms`
   - **macOS:** `~/Library/Application Support/net.Beige.Beige/roms` or `~/Library/Application Support/Beige/roms`

You can also point Beige at any folder with `--rompath <path>` (or `-R <path>`).

However you install the set, the folders in this repository (`machines`, `video`, `sound` and so on) must sit **directly** inside `roms`. For example, a ROM's path should look like `roms/machines/...`, not `roms/Beige-romset-main/machines/...`.

### Option 1: Clone the repository (recommended)

Cloning makes updating a one-line job. You need [Git](https://git-scm.com/).

Open a terminal in the folder where `roms` should go (next to the Beige executable, for example) and run:

```
git clone https://github.com/BeigeEmu/Beige-romset.git roms
```

That creates the `roms` folder with the whole set inside it. If a `roms` folder already exists there, move it out of the way first: Git won't clone into a folder that isn't empty.

#### Updating

New ROMs are added all the time. To get them, open a terminal **inside** the `roms` folder and run:

```
git pull
```

This also removes any ROMs that were taken out of the set.

### Option 2: Download as a ZIP

1. On this page, click **Code**, then **Download ZIP**. You can also use this direct link: <https://github.com/BeigeEmu/Beige-romset/archive/refs/heads/main.zip>
2. Extract the ZIP.
3. **Watch out for the extra folder.** The ZIP doesn't extract straight into the ROM folders. Everything is wrapped in one extra folder named `Beige-romset-main`. Either rename `Beige-romset-main` to `roms`, or move everything *inside* it into your `roms` folder. Don't leave `Beige-romset-main` inside `roms`, or Beige won't find anything.

#### Updating

A ZIP can't update itself. To update, download a new ZIP and replace your `roms` folder with it. Replace the folder rather than copying over the old one, so that ROMs taken out of the set don't linger.

## License

All files in this repository are the property of their respective copyright owners, and are made available here in the interest of preservation. There is no warranty of any sort, to the extent allowed by applicable law.
