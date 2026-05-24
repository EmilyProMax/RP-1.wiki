So, you want to download and install your favorite PR (Pull Request) because it's got some handy new features you want to try, but you can't bother to wait until the mod releases to try it out as intended. Be warned, not all pull requests are of good quality, and some might just break your game. (I should know)

There's 2 types of Pull Requests that we need to consider.

---

## No compilation needed!

For the first type, let's take a look at the [Early Lunar Habitation program](https://github.com/KSP-RO/RP-1/pull/2582) PR for RP-1, merged in [v4.4.0.0](https://github.com/KSP-RO/RP-1/releases/tag/v4.4.0.0).
Open up the "Files Changed" tab to see what this PR changes.

<img width="850" height="191" alt="image" src="https://github.com/user-attachments/assets/867f1e49-f15e-4cd8-af4e-7cb082c11abe" />

Now take a look at the left side of your screen to see what folders the changes take place in.

<img width="957" height="1184" alt="image" src="https://github.com/user-attachments/assets/fbc73a88-ed87-4693-a61d-7a5e6d7ce749" />

If *all* of the changes are contained within `GameData` (or, for RP-1, in `Source/Tech Tree`)*, then congratulations, you've got a **GameData-only PR**. All you need to do for this type of PR is open the repository that the PR is stored under by clicking the text where the arrow is pointing.

###### *More specifically, if none of the changes include a change to a file ending with `.dll`, `.cs`, `.csproj`, and/or `.sln`. (assuming everything is in C#)

<img width="1056" height="196" alt="image" src="https://github.com/user-attachments/assets/b6fee43d-36ee-4d5d-a3bb-a912c7560bba" />

Now, you can follow the standard process of [downloading a mod from the source code](https://github.com/KSP-RO/RP-1/wiki/How-To-Install-a-Mod-From-Github#grabbing-a-branchs-source-code-the-less-common-way-to-install), being careful not to delete any `.dll` files present in your original install. If you're downloading multiple PRs and they edit the same file, try to combine them in the least destructive way possible, keeping attention to how the changes were structured originally. For RP-1, you can ignore any changes made to Source/Tech Tree, as they won't affect gameplay for you.

---

## Compilation needed

For the second type, let's take a look at [this PR](https://github.com/KSP-RO/RP-1/pull/2569) for RP-1. If you open up the "Files Changed" tab, you'll notice that there are files changed that are *not* in `GameData` or `Source/Tech Tree`.

<img width="922" height="656" alt="image" src="https://github.com/user-attachments/assets/c7c50ac8-c679-496c-9c91-b44c5b370c73" />

This means that simply copying the repository's source code won't work if the source code doesn't contain an updated `.dll` file. (it most likely won't for a PR)

You have three options from here.

If you see a release page in the PR's repository, then they've likely built the `.dll` for you. How nice!

<img width="327" height="168" alt="image" src="https://github.com/user-attachments/assets/b3f567b9-42da-4956-8459-1fecb777853e" />

Open the release page, follow its instructions, and download the mod through there.

If not, go back to the conversations tab of the PR.

<img width="955" height="200" alt="image" src="https://github.com/user-attachments/assets/c1a196e9-a9c9-45dc-9d4a-77c2ab328c14" />

If you see a message that contains a `.zip` file, then great! That will work perfectly fine as well, just download that normally.

<img width="1169" height="236" alt="image" src="https://github.com/user-attachments/assets/43d39f23-03b1-46d4-9052-5ca80377917e" />

If still not, then you're mostly out of luck at this point. You could try either building the source code yourself to generate the `.dll` files, or asking the PR author (nicely) to generate them for you.