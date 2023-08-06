* [Download + Install](../#download--install)
	* [Update Editor](../#update-editor)
* [Create Project](../#create-project)
	* [Add Game Content](../#add-game-content)
	* [Buy Marketplace Content](https://www.unrealengine.com/marketplace/store)
	* [Update Project](../#update-project)
* [View Workshop](https://steamcommunity.com/app/611300/workshop/)

![Compile Shaders](https://github.com/tracerinteractive/TaskForce/assets/43829991/0e3d0425-a832-4ee0-8948-11198021bdca)

Once you've created a new project, you can jump into any of the following tasks:

* [Game Content](../#add-game-content) - Extract content from your game install into your project
* [Map Creation](Create-Map) - Make a new folder structure using your desired map name
* [Map Uploading](Upload-Map) - Submit a valid map and folder structure to the workshop
* [Map Development](Develop-Maps) - Learn how to build maps with Unreal Engine 5

> The project template comes with an example map so you can start anywhere...
> - Upload the example map to test subscribing, downloading, and playing
> 	- Host a public or private lobby to test the map with other players
> - Begin customizing the example map and then upload, ect
> 	- Or even a demo map from a marketplace asset pack 
> - Build a new map from scratch and then upload, ect

---

### Clone Repository

The engine installation supports *AUTOMATIC UPDATES* when using the `Install.bat` file.
> You can download the batch script here:  
> [github.com/tracerinteractive/TaskForce/blob/main/Install.bat](https://github.com/tracerinteractive/TaskForce/blob/main/Install.bat)

Just click the icon in the corner to download the file.

![Download Script](https://github.com/tracerinteractive/TaskForce/assets/43829991/5d9054e8-115b-4f98-a595-1ca8ba2dc40c)

Once downloaded move `Install.bat` to your desired installation drive and run the script.
> :warning: You must have [git](https://git-scm.com/download/win) installed to run the `Install.bat` and `Update.bat` files!

![Run Install](https://github.com/tracerinteractive/TaskForce/assets/43829991/d92515dc-afe4-4eca-bdae-353243240972)
> This shows an install on the `C:\` drive, but you can use any drive you'd like.

**Do not login using the GitHub popup!** It doesn't work anymore so just close it...

![GitHub Login](https://github.com/tracerinteractive/TaskForce/assets/43829991/e0927bfc-31b3-41fa-8b42-88a3ac03ef6a)

After the popup is closed you should see this message in the command prompt:

![Username Prompt](https://github.com/tracerinteractive/TaskForce/assets/43829991/49128b9e-8640-4f0a-8914-4d7592762fe3)

Type your GitHub username and hit enter. **Do not type your password!**

![Password Prompt](https://github.com/tracerinteractive/TaskForce/assets/43829991/38ce4289-53f6-49a0-9f01-4d5ec103b874)
> :warning: You must use a GitHub personal access token as your password.

#### Personal Access Token

To generate a token click your account icon in the top-right of GitHub and go to settings.

![GitHub Settings](https://github.com/tracerinteractive/TaskForce/assets/43829991/f5c4583b-b145-4f87-9d5a-95654d45e738)

Then go to the *Developer settings* section at the bottom.

![Developer Settings](https://github.com/tracerinteractive/TaskForce/assets/43829991/105ec587-d569-4e88-99d4-fad8cd699cd6)

Expand the *Personal access tokens* tab, go to *Tokens (classic)*, and click the *Generate new token* button.
> You should generate a classic token *for general use* (not a *fine-grained, repo-scoped* token).

![Tokens Classic](https://github.com/tracerinteractive/TaskForce/assets/43829991/2a760f88-30b5-4d03-9f9e-9584d6731952) ![New Token](https://github.com/tracerinteractive/TaskForce/assets/43829991/3fc47e69-1122-4632-b867-c5c62b46cc26)

Set the *Note* to `taskforce` and a desired expiration. Also define access for the *repo* scope.

![Token Settings](https://github.com/tracerinteractive/TaskForce/assets/43829991/85730b38-720e-4c02-8894-0aec2d38c006)

Then click the *Generate token* button at the bottom.

![Generate Token](https://github.com/tracerinteractive/TaskForce/assets/43829991/1e616619-726c-440e-be7d-a44720a14257)

To copy your *Personal access token* click the button next to it.

![Copy Token](https://github.com/tracerinteractive/TaskForce/assets/43829991/e1f05d44-71b2-49c5-9eb4-7cc3876975a8)

Now paste the token into the command prompt and hit enter to clone the repository.
> :warning: You must have a GitHub account [linked](../#link-accounts) to an Epic Games account! 

![Paste Token](https://github.com/tracerinteractive/TaskForce/assets/43829991/93cf270b-e60a-4b87-9487-55e2cd37eb6a)

#### $\textcolor{red}{\textsf{The text in a password prompt is BLANK, so the token will be HIDDEN when you paste!}}$ 

> You can paste into a command prompt by right-clicking on the window title bar...  
> ...or even by right-clicking anywhere inside the command prompt window.

![Clone Command](https://github.com/tracerinteractive/TaskForce/assets/43829991/128ad41a-6a18-42fc-bcba-fd6acc903134)

After the repository is cloned you should see the `UnrealEngine-taskforce` folder on your drive.

![Install Folder](https://github.com/tracerinteractive/TaskForce/assets/43829991/628e0c10-893d-4f6b-8e9a-97cf0c9f02a7)
> You can delete the `Install.bat` file since it is no longer needed.

Right-click on `Setup.bat` and select "Run as administrator" to install the engine.

![Run Setup](https://github.com/tracerinteractive/TaskForce/assets/43829991/039f7c24-0d4c-4616-bee9-f5c0b847529d)

Once the setup is complete double-click on `Launcher.bat` to boot the editor.
> You can drag and drop `Launcher.bat` (using the *right mouse button*) to create a shortcut.

![Start Launcher](https://github.com/tracerinteractive/TaskForce/assets/43829991/328b1d12-d8bf-4ef0-a40d-1e95aba81a24)
> Or you can create a shortcut to `Engine\Binaries\Win64\UnrealEditor.exe` instead.

**You have now successfully installed the Task Force Editor!**

### Update Editor

If an editor update is required just double-click the `Update.bat` file.
> :warning: DO NOT LEAVE THE EDITOR OPEN WHEN UPDATING THE INSTALL!

![Run Update](https://github.com/tracerinteractive/TaskForce/assets/43829991/09640fae-292d-4e2b-9007-571738d54b8c)

The latest files will be downloaded and updated automatically by git.
> You should also [update projects](../#update-project) and [game content](../#add-game-content) after the editor is updated.

![Pull Command](https://github.com/tracerinteractive/TaskForce/assets/43829991/eafb4822-3bfe-4c21-91ae-345272cd6c63)

**You have successfully updated your editor!**
