Don't have any prior experience making websites? The word "npm" means absolutely nothing to you? Don't want to install a bunch of stuff onto your PC? No problem.

# Getting started
In this tutorial, you will not have to download any additional software or install anything on your machine. You will do everything in your browser. You do not need anything but your GitHub account. 

There are three methods that you could use to edit code on your browser. Personally, I recommend [Method #3.](https://github.com/bloodpraxis/rogue-trader-character-sheet/wiki/Absolute-Beginner-Tutorial/#method-3-codespace)

There's a [a downside to all these](https://github.com/bloodpraxis/rogue-trader-character-sheet/wiki/Absolute-Beginner-Tutorial#downside).

Please weigh the pros and cons before proceeding. 

# What you need
* A GitHub account and have logged into it
* Willingness to learn

# Fork
To get the codebase to be editable, you must first create a copy of the codebase under your own account.
1. Navigate to the [repository's page](https://github.com/bloodpraxis/rogue-trader-character-sheet)
2. Click `Fork`
![Fork Button Location](https://docs.github.com/assets/cb-34352/mw-1440/images/help/repository/fork-button.webp) 
3. (Optional) If you want to, you can change the repository's name and description. However, it's easier to go through the tutorial with it being unchanged.
4. Click 'Create Fork'
5. You should be redirected to the fork that you have created.
Alternatively, go to your profile at github.com/`[yourusernamehere]` or click your profile picture on the top right > `Your Profile`. On your profile page, click the `Repositories` button and go to the fork that you have created.

# Get it all online
To make your changes public and viewable with a shareable link at `[yourusernamehere].github.io/rogue-trader-character-sheet`, a process called deploy must be done. 

There are a few thing included in this repository that aid this process.

## GitHub Actions

Navigate to your repository's page. The URL should follow the pattern `github.com/[youruernamehere]/rogue-trader-character-sheet`

Click on `Actions` and enable them.

![enable workflow](https://github.com/user-attachments/assets/41d3521f-9f6b-42bc-a177-7ef3a31af358)

After enabling workflows, you should end up with these two:

![workflows](https://github.com/user-attachments/assets/0f8649f9-9cf5-4a04-94cd-e2834aa2b4d6)

Click and run the `Manual Build and Deploy` workflow.

![run workflow](https://github.com/user-attachments/assets/3749498c-5dd0-46f3-8c6b-c64dcae7c443)

After running this workflow for the first time, you should now have a branch called `gh-pages`.

Navigate to the `Settings` tab, scroll down to `Pages`. Set `Build and deployment source` to `Deploy from a branch`. 

Set the branch to `gh-pages` and click Save.

![gh pages setup](https://github.com/user-attachments/assets/2d3b138e-9e9a-4e74-ab81-26176b6049b3)

Wait for a little, and when you go back to the `Code` page, you should see something like this on the bottom right side.

![deployment success](https://github.com/user-attachments/assets/e190ca0a-9018-4485-94b6-20b352ec6eb3)

You can click on it, and on the page that opens up, there will be a link to your live website.

# Edit 

I recommend Method #3, but there are useful things in the two that I written before I found out about 3, so I'll be leaving all as is.

## Method 1: Edit directly on GitHub.com

1. Navigate to your repository's page. The URL should follow the pattern `github.com/[youruernamehere]/rogue-trader-character-sheet`
2. Click on the `Code` tab.

![image](https://github.com/user-attachments/assets/d4c2fb2f-2501-4986-85f5-aaa1a52d50df)

3. Everything you need to edit should be in the `src/lib/components/Data/` folder shown above.

For example, if you want to edit `Biography.svelte`. Click on the file name as shown on the image above. 

A preview of the file shall be shown as this image below. 

![image](https://github.com/user-attachments/assets/43634084-339e-4197-83f3-d1427fe58f21)

Click the pencil icon and choose "edit in place" to start editing.

When you are done, click `Commit changes...` 

![image](https://github.com/user-attachments/assets/bfeb60a9-2b38-45d2-b2f9-d66ec36ac9fc)

And write your commit message.

![image](https://github.com/user-attachments/assets/5271915d-dae4-4c76-ba66-ff82d49429be)

When you're done, click "Commit changes". Your changes will be deployed automatically and shows up at `[yourusernamehere].github.io/rogue-trader-character-sheet/`

⚠ Be very careful with syntax when editing directly on GitHub.com. There's no error checking, so if you forgot a `,` or a closing bracket, it could crash your entire website.

And that's when Method 2 comes in handy.


## Method 2: Edit on GitHub.dev

GitHub.dev provides basic error checking. Still not the best, but it is free. Before editing, please wait for a few seconds for this feature to load.

![image](https://github.com/user-attachments/assets/4531a36d-ea0e-4dee-b1ce-dddc818b91a6)

Example: a `,` is missing after `originTabOpen: true`. The code editor would warn the user.  

![image](https://github.com/user-attachments/assets/994198a4-38e0-4460-a306-506a60bc7cb1)

### Setup

1. On your repository's page, take a look at the URL e.g `github.com/[yourusernamehere]/rogue-trader-character-sheet`
2. Replace the `.com` in the url with `.dev` -> `github.dev/[yourusernamehere]/rogue-trader-character-sheet`
3. Log in and start editing. The files that you should be editing can be found in `src/lib/components/Data/` as shown in the screenshot above.

If you are interested, you can read more about [the GitHub.dev web-based code editor here](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor).

### Deploy
1. On the left toolbar, click the fourth button - `Source Control`.

If you are unfamiliar with source control, it is like a save file in game. [Read more about it here](https://docs.github.com/en/codespaces/developing-in-a-codespace/using-source-control-in-your-codespace#publishing-a-codespace-created-from-a-template)
![source control 1](https://github.com/user-attachments/assets/602bb1ae-a927-486a-8519-49bdecd3724f)

2. Stage the change or changes that you have made. Write something in the bar on top to describe what kind of changes you have made. It is recommend that you do this often. If your website somehow broke, you will have many check points to go back.

![stage changes](https://github.com/user-attachments/assets/d4147b01-6acc-4ace-b9ea-cbcfd6594498)

3. Click `Commit & Push`.
4. After committing these changes, it will take a minute or two for GitHub to publish your changes.
5. View your hard work at `[yourusernamehere].github.io/nameoftherepo`

If you had not change the repository's name when forking it, then it should be live at `[yourusernamehere].github.io/rogue-trader-character-sheet/`

## Method 3: Codespace
Codespace has uses the same code editor as GitHub.dev, however it provides terminal access. You can preview changes to your website before pushing it online, and it has the best error checking of all the above methods. However, it is only free for a certain amount of usage time each months.  

[Read about GitHub.dev vs Codespace here](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor#codespaces-and-githubdev)

[Read about Codespace free plan here](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-codespaces/about-billing-for-github-codespaces#monthly-included-storage-and-core-hours-for-personal-accounts)

# Setup

1. Using the "Code" dropdown, click on "Create Codespace"

![create codespace](https://github.com/user-attachments/assets/114f0d0a-56ab-4aeb-808b-650e89e4fa58)

You should be greeted with something similar to this. 

![codespace start](https://github.com/user-attachments/assets/cd403f94-f31c-4cdc-9ad9-d3b5c042cf77)

The bottom section is the Terminal. If it is not open by default, you can press `Ctrl + `` to open the terminal.

2. In the terminal, type `npm install`

3. After the command finished, type `npm run dev` to start development server.

![run dev](https://github.com/user-attachments/assets/7a0a4e5a-aa30-4b7c-9b5f-af2da4349f26)

Click "Open in Browser" to preview the current state of your website.

4. Start editing. Any changes you made will be visible on the preview when you save a file. 

Additionally, If there are any pop up that suggest installing extensions, click install and or enable. 

![enable extension](https://github.com/user-attachments/assets/899c7a92-3d04-4c93-8540-f8b255ac3ef9)


![install extension codespace](https://github.com/user-attachments/assets/613c3e0c-b882-41e2-bdcb-e28f1967ef54)

## Deploy

When you are happy with the changes you've made, it's time to deploy them to your live website [using GitHub Pages.](https://github.com/bloodpraxis/rogue-trader-character-sheet/wiki/Absolute-Beginner-Tutorial/#deploy)
 

# Downside
Free hosting on GitHub Pages means your repository is public. That means, your un-minified, pre-obfuscation source code is be public. Anyone could create a copy of it by [Forking it](https://github.com/bloodpraxis/rogue-trader-character-sheet/wiki/Absolute-Beginner-Tutorial#fork)
