# Uploading your RP-1 Save to the Career Log

The [RP-1 Career Log Web App](https://rp1careerlog.com/), known affectionately as the "Spyware" by the community*, is the best place to compare your RP-1 saves with other RP-1 players. The process of uploading your saves is fairly simple.

###### *not actually a spyware

First, head to the website linked above, and [log in](https://rp1careerlog.com/Identity/Account/Login) with your Github account in the top right corner. If you don't have a Github account, you'll need to make one [here](https://github.com/signup). 

<img src="https://i.imgur.com/ZZoVcsV.png" height="400"/>

Once you've signed in, click on your name in the top right corner.

<img src="https://i.imgur.com/K0K8UeG.png" height="400"/>

Scroll down and fill out these details to make a new career on the website. Hit "Save" when done. You can always change these details later as well.

<img src="https://i.imgur.com/lvS8JtA.png" height="400"/>

Scroll up and find your new career's token (the center value). Copy this to your clipboard.

###### Don't share your token with anyone! If you do, they will be able to save careers to your career log.

<img src="https://i.imgur.com/xEmv4ct.png"/>

Finally, open KSP and open the RP-1 menu. Go to the "Career Log" tab. Enter your saved token into the "Token" box, and enter the following string in the "Server URL" box:
`https://rp1careerlog.com/api/CareerLogs/`

<img src="https://i.imgur.com/rbr9u4w.png" height="400"/>

Hit "Export to Web", and you're done! Keep in mind that the career log will not be uploaded automatically as you play; you will have to hit "export to web" every time you want to update the data on the website. It should update within a few seconds after you hit that button.

In the website, you can hit "Logs" to see other people's career logs, or hit "Records" to see the best times that speedrunners have been able to accomplish.

###### Note: If you want to see the exact time that a record was completed, instead of just the day, do the following: Open up the dev console (`Ctrl + Shift + I` on most browsers) and switch to the network tab. Then click on the record you want to view, and then click on the corresponding entry in the network tab. Now switch to the responses tab within, and you can see the exact "date" entry for each record log. An example is shown below:

<img src="https://i.imgur.com/zgBeCav.png" height="400"/>