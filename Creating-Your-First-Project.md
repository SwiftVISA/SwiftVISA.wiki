# Creating Your First Project

**Note:** SwiftVISA currently is only compatible with macOS 10.14 (Mojave) and higher and NI-VISA 18.0 and higher.

## Downloading the Framework

To get started make sure you have NI-VISA 18.0 or higher installed.

Then download the SwiftVISA framework. The latest release can be found under the releases tab above, or by clicking [here](https://github.com/SwiftVISA/SwiftVISA/releases).

After downloading, unzip the folder, and open the contents. There should be a single file called "SwiftVISA.framework".

## Creating the Project

First verify that you have the latest version of Xcode installed. If you do not have Xcode installed, download it [here](https://apps.apple.com/us/app/xcode/id497799835?mt=12). If you are unsure whether or not you have the latest version of Xcode, navigate to the Mac AppStore and select the update tab on the right. If there are no updates available for Xcode, you have the latest version. Otherwise, install the updates.

1. Open Xcode
2. Select "Create a new Xcode project"
3. Select the "macOS" tab at the top of the sheet
4. Select "Cocoa App" and press "Next"
5. Type in "MyFirstSwiftVISAApp" for the product name
6. Enter an organization name and identifier (these can be anything you want)
7. Make sure that the "Use Storyboards" box is checked
8. Once your sheet looks something like the image below, press "Next"

<p align="center">
  <img src="https://github.com/SwiftVISA/SwiftVISA/blob/master/Wiki%20Resources/Xcode%20Project%20Screenshot.png" alt="Screenshot" width="731"/>
</p>

9. Choose a directory to place your project in and press "Create"
10. Select the project file at the very top of the sidebar on the left (the item with the title "MyFirstSwiftVISAApp" and a blue icon next to it)
11. Make sure the "General" tab is selected, and the first item under "Targets" is selected

<p align="center">
  <img src="https://github.com/SwiftVISA/SwiftVISA/blob/master/Wiki%20Resources/Xcode%20Project%20Screenshot%202.png" alt="Screenshot" width="1072"/>
</p>

12. Scroll down to where it says "Embed Binary Frameworks"
13. Click the plus icon and select "Add Other…"
14. Navigate to your downloads directory, select the SwiftVISA.framework file, and click "Open"
15. Make sure that the "Copy items if needed" box is checked and click "Finish"
16. Click the Capabilities tab and turn off app sandboxing

<p align="center">
  <img src="https://github.com/SwiftVISA/SwiftVISA/blob/master/Wiki%20Resources/App%20Sandbox.png" alt="Screenshot" width="1072"/>
</p>

17. Open the "ViewController.swift" file
18. Under the line `import Cocoa` add the line `import SwiftVISA`
18. Press the run button in the window's toolbar

Congratulations! You have just ran your first app using SwiftVISA!