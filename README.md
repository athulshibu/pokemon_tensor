# Pokémon Essentials

Based on Essentials v22.

You can build your fangame on top of a fork of this repository. Doing so will let you update your fangame with improvements made to this repo as soon as they are made.

## Usage

1. Fork this repo.
2. Get a copy of Essentials v22 (a download link cannot be provided here).
3. Clone your forked repo into the Essentials v22 folder, replacing the existing files with the ones from the repo.

From here, you can edit this project to turn it into your fangame/develop mods. When this repo is updated, you can pull the changes to update your fork and get the updates into your fangame/modding environment.

## Scripts

The scripts no longer live in the Scripts.rxdata file. They have been extracted into separate files and placed in the Data/Scripts/ folder (and subfolders within). This makes it easier to work with other people and keep track of changes.

The scripts are loaded into the game alphanumerically, starting from the top folder (Data/Scripts/) and going depth-first. That is, all scripts in a given folder are loaded, and then each of its subfolder is checked in turn (again in alphanumerical order) for files/folders to load/check.

### Extracting and reintegrating scripts

This repo contains two script files in the main folder:

* scripts_extract.rb - Run this to extract all scripts from Scripts.rxdata into individual .rb files (any existing individual .rb files are deleted).
  * Scripts.rxdata is backed up to ScriptsBackup.rxdata, and is then replaced with a version that reads the individual .rb files and does nothing else.
* scripts_combine.rb - Run this to reintegrate all the individual .rb files back into Scripts.rxdata.
  * The individual .rb files are left where they are, but they no longer do anything.

You will need Ruby installed to run these scripts. The intention is to replace these with something more user-friendly.

## Files not in the repo

The .gitignore file lists the files that will not be included in this repo. These are:

* The Audio/, Graphics/, Plugins/ and Screenshots/ folders and everything in them.
* Everything in the Data/ folder, except for:
  * The Data/Scripts/ folder and everything in there.
  * Scripts.rxdata (a special version that just loads the individual script files).
  * messages_core.dat, which contains common messages and is useful for translation projects.
* A few files in the main project folder (two of the Game.xxx files, the RGSS dll file and errorlog.txt).
* Temporary files.


# Your requirements when starting from a remote PC

### 1. Download Steam 
A. Go to [Steam website](https://store.steampowered.com/about/) and download the client.
B. Download RPG Maker XP

### 2. Download VS Code
A. Download from [VS Code](https://code.visualstudio.com/download) website.

### 3. Download Git
A. Download from [Git](https://git-scm.com/install/windows) website.

### 4. Download Tabby
A. Download from x64 exe from [Tabby repo](https://github.com/Eugeny/tabby/releases/tag/v1.0.230).

B. Install all the `Customizations\*.ttf` to install fonts.

C. To customize Tabby to your preferences, paste the `Customizations\config.yaml` file to `%APPDATA%\tabby`.

D. To customize Clink to your preferences, paste the `Customizations\.inputrc` file to `%LOCALAPPDATA%\clink`. If that does not contain clink, you can find the right state location using `clink info`.

E. You might also further want the following settings for Clink if it isn't already set.
```
clink set autosuggest.strategy completion
clink set autosuggest.enable true
clink set autosuggest.hint false
```
This needs to be set every new time you run Tabby

F. Just FYI, you'd have to close and re-open Tabby for these changes to be reflected.

### 4. Download GIMP
A. Download and install [GIMP](https://www.gimp.org/downloads/).

### 5. Install and the MCP Server
A. Install [NodeJS](https://nodejs.org/en/download)

B. Install [Codex Desktop](https://openai.com/codex/)

C. Install RPGMakerXP Pokemon Essentials MCP Server using the following command
```
npm install -g rpgmaker-pkmn-essentials-mcp
npm list -g --depth=0
```

D. Edit Codex's config file `notepad "%USERPROFILE%\.codex\config.toml"` by appending the following to it
```
[mcp_servers.pokemon_essentials]
command = "cmd.exe"
args = ["/d", "/c", "npx.cmd", "-y", "rpgmaker-pkmn-essentials-mcp@2.0.0"]
startup_timeout_sec = 120
tool_timeout_sec = 180
enabled = true

[mcp_servers.pokemon_essentials.env]
RPGMAKER_PROJECT_PATH = "C:/Users/PC/Downloads/pokemon_tensor"
```

E. Run the MCP server
```
npx -y rpgmaker-pkmn-essentials-mcp
```
You can now open a new Codex Work window from the desktop app. Test if the MCP server is accessible using the following prompt
```
Use the pokemon_essentials MCP server to list all existing maps in my Pokémon Tensor project. Identify the classroom maps and report their names, IDs, dimensions and tilesets. Do not modify anything.
```


### 6. Sources for Graphics
A. [Tilesets](https://docs.google.com/document/d/1oljKeOK1LBnkr3RYBmH1o4wSRY9gALgyDbHpqQSu0vU/edit?pli=1&tab=t.0)