This guide assumes no prior knowledge about GitHub, but does assume that you know what changes you want to contribute to a project.

## Basics

First off; if you have not already, you need to [create a GitHub account](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home).

To be able to submit changes to a project, you need to go to the github page of the project and click "fork" in the top right corner. This creates a ***Separate copy of the project*** that you can change without it affecting anything in the original project.

<img src="https://user-images.githubusercontent.com/62522391/175009508-5d83993f-1fb1-48bf-b678-886061720b5f.png" width=800/>


## Add your change
With your new copy of the project, you need to add your change. This can be done in several ways, some of which are covered here.
### Visual Studio Code for the Web
One of the easiest ways for making a simple change is the web version of Visual Studio Code (VSCode). Web-VSCode is accessed by pressing `.` while having your fork of the project open in your web browser. (Visual Studio Code on Desktop is very useful for larger changes too, covered [below](https://github.com/KSP-RO/RP-0/wiki/_new#visualstudio-code))

It's easiest to keep track of your changes if you make them to a new branch instead of to `master`. You can make a new branch in web-VSCode by clicking the name of the current branch in the bottom left of the window and then `Create New Branch...` in the dialog that pops up.

![image](https://user-images.githubusercontent.com/62522391/172427308-b3c48f63-043a-4a90-8929-845cee90e796.png)

With a new branch set up in web-VSCode, you need to make your changes to the files.

After adding your changes in web-VSCode, the changes need to actually be added to the project. This is done under the "Source Control" tab in VSC.

![image](https://user-images.githubusercontent.com/62522391/172428182-f4464cbb-7ab1-4908-8983-c1a4b70c9951.png)

Here you have all of your changes under the "Changes" header. Clicking on a file here will bring up a split window where you can compare the file before and after the change. Hovering over a file in this list will reveal 3 icons, "Open File", "Discard Changes" and "Stage Changes". Clicking "Stage Changes" will move the change from the "Changes" header to a new "Staged Changes" header. Only changes that are staged will be included in the actual project when you commit them.

After staging your changes, add a commit message shortly describing what your change does, and click "Commit and Push". This adds the change to your personal fork of the project.

![image](https://user-images.githubusercontent.com/62522391/172429089-0e1b664c-79a5-4346-a2ce-eaee508d4be6.png)

Now you need to create a Pull Request to request the change to be merged into the original repository.

### VisualStudio Code

## Making a Pull Request

Go to your fork of the repository on GitHub. GitHub should have detected the new change and show a box asking you if you want to create a Pull Request. Alternatively, if this isn't showing, using the `Contribute` button does the same thing.

![image](https://user-images.githubusercontent.com/62522391/172429542-038fd418-4744-4a90-898b-fe744b82ce75.png)

Click the "Compare & pull request" button. Here you can change the title of the PR or add comments. If you want to contribute to a branch other than the Master branch, you will need to change the "base:" field. If you scroll down, you will be able to see all the changes that will be included in this PR. Make sure that they are what you expect.
