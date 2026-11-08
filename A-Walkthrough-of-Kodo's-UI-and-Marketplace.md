# A Walkthrough of Kodo's UI and Marketplace

This page will introduce you to Kodo's UI and help you install your first `.kox` extensions.


## The UI

Kodo is developed around having a simple, easy-to-use UI, designed for absolute beginners. This section will walk you through the highlights.

### The Home Screen

After completing the tutorial, you will be directed to the home screen.

<img width="800" height="420" alt="Kodo home screen" src="https://github.com/user-attachments/assets/3a260049-3758-44f6-84eb-abacfa063e72" />

**Elements:**

Immediately visible is the central row of three buttons: New File, Open File, and Open Folder. Below that, you will find the Recents card. As you open files in Kodo, files will appear in this card and can be pinned for quick access later.

A version pill is visible. This will let you know at a glance which version of Kodo you're running at a glance (try clicking that pill 7 times in a row!). If the version you are running has a letter appended to it (eg., v2.2.0a), this signifies that you are running a hotfix release. No further action is needed.

On the right-hand side of the UI, the News/What's New panel is visible (click the headings to toggle between the two). The News panel contains real-time updates and news from Kodo devs, and the What's New panel shows your current Kodo version and its release notes. Click Refresh to quickly check for Kodo updates.

Above that, a small Marketplace chip is visible along with links to our socials, website, GitHub repository, and Releases page. If a red dot appears near the word Marketplace, that means that you have either hit GitHub's API rate limits or that you do not have an internet connection.

At the far left, you'll see the Activity Bar. This is the primary way to navigate Kodo's interface.

**Activity Bar (top to bottom):**

- Home: Go/return to the Home Screen.
- Editor (pencil icon): Go to the Editor. If in this mode with no files open, the Home screen is displayed, along with the command palette.
- Git Source Control (if enabled): Toggle the Git Source Control panel. This is enabled in Settings.
- New File
- Open File
- Open Folder
- Marketplace: Download language extensions, compilers, plugins, and themes. Additionally, view your installed Kodo extensions here.
- Settings: Manage your Kodo preferences.

Plugins can manage and create their own activity bar entries.

At the bottom, the status bar is visible. On the home screen, this allows you to quickly launch the integrated terminal. More functionality is available in the editor screen; this will be detailed in the Editor page.

---

## The Marketplace

Kodo's Marketplace allows you to download `.kox` extensions from our catalogue. 

<img width="800" height="420" alt="Kodo Marketplace" src="https://github.com/user-attachments/assets/3123b9ce-8bb2-47be-9dfe-607ea97af2f3" />

Use the tabs at the top of the screen to navigate between and install the extensions you wish to use.

Kodo delivers language support through extensions. Downloading the extension for a particular language enables syntax highlighting, LSP features, and code completion. Without these, your code file will render and be formatted as plain text.

If a language you wish to use is missing, either a) create an Issue on GitHub requesting the language be added as an extension, or b) make it yourself! Detailed instructions can be found in the Contributions section of this Wiki.

Installed extensions can be uninstalled or updated from the Installed tab. Kodo notifies you if an extension has an update available, or you can set Kodo up to automatically update your extensions.

---

With your extensions downloaded, you're ready to code! See the Editor page for a rundown of how to edit code in Kodo.
