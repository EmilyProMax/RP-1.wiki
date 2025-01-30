Don't know how to install a mod from Github? Have no clue what folder belongs where? Never fear, here's a guide.

There are two main ways to install a KSP mod off Github. We'll go over both of them: 1) installing from a packaged release and 2) downloading a branch and extracting the /GameData contents.

## Downloading a release (the recommended way to install)

### 1. On the release page (looks like this) there will be one or more zipped folders. Click it to download.

_Note: for future reference, to navigate to the releases page from the main github repository page, click [the releases button](https://i.imgur.com/yiMHDFp.png)._

![](https://img001.prntscr.com/file/img001/45IHGqnSQB6q6HquC8y70w.png)

### 2. Extract it into GameData.

The contents of the .zip will vary, but generally there will be a /GameData subfolder you will copy over into your KSP GameData like the normal method.

## Grabbing a branch's source code (the less common way to install)
Note: Some mods may need you to build the mod from the source code instead of just copying the GameData into your save folder. This is a complicated process, so using Releases is more recommended.

### 1. Choose the branch you want (you will generally want master).

![](https://img001.prntscr.com/file/img001/NOdyooASTGKw-1ZWvS_uNg.png)

### 2. Press the green "Clone or Download" button and choose the the zip option.

![](https://img001.prntscr.com/file/img001/s-WpDM8YQQiQ_PuHWX1cmQ.png)

### 3. In the downloaded zip, navigate to the GameData folder.

![](https://i.imgur.com/svtzw1M.png)

### 4. Copy the contents into your KSP GameData folder. 
If you are updating or replacing a mod, you will likely need to delete the preexisting folder(s) of the same name before you copy it over. 

_Note: this isn't always the case, occasionally mods will just need to update a single file in an existing folder (ROTanks does this to /GameData/RealFuels/Plugins/RealFuels.dll), and thus will only contain that file in the packaged folder. In this case, removing the existing folder will break your install. Best practice is to always check that the contents of both folders looks reasonably similar before replacing the old one._

![](https://i.imgur.com/gHEE0Ir.png) 

_Note: as for all things github, when in doubt, consult the mod wiki or repository readme (hopefully the mod author wrote one!) To find the readme, it will be in the downloaded branch/release folder as /README.md or displayed on in pretty markup on the main repository page when you scroll down._

Congrats, that's it!
