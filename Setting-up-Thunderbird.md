TUNIC automates the process of downloading newsgroup MBOX files, but in order to actually browse them, the program [Thunderbird](https://www.thunderbird.net) is recommended. While it's primarily designed for email, it's also fully capable of browsing Usenet mailboxes if configured properly.


# CONFIGURING THUNDERBIRD FOR THE FIRST TIME

The first step is to [download and install Thunderbird](https://www.thunderbird.net/en-US/download/). Go through the setup process until you get to the screen asking you to connect an email account. In order to properly use Thunderbird, it requires that at lease one email account be set up, but it doesn't actually have to be a real one. Put in whatever you want here, and click the "Continue" button.
<img width="1071" height="968" alt="setup with fake email square copy" src="https://github.com/user-attachments/assets/fe8a53d4-b9b8-496a-b802-1e4a79688834" />

At this point, Thunderbird will load for a couple of seconds, before throwing an error message and dropping you into the manual account setup. Ignore all the boxes, scroll down, and click the "Advanced config" near the bottom. Click the "OK" button to confirm that you're fine with your improperly setup email. 
<img width="1071" height="968" alt="failed to find email copy" src="https://github.com/user-attachments/assets/be0ac74d-5b20-49b6-9bcb-02c60cd2a37b" />


You've now successfully set up your fake email and unlocked all of Thunderbird's features. Next, we need to install a plugin to make importing mailboxes easier. After the email setup, you'll be dropped into a "Server Settings" page. Again, ignore all the boxes on the screen, and click "Add-ons and Themes" near the bottom left. Once the list of recommended plugins loads, locate the search bar at the top of the window, and search "ng import". 
<img width="1071" height="885" alt="after setup copy" src="https://github.com/user-attachments/assets/73794076-8a4a-4a64-8850-21bd6bb18926" />
<img width="920" height="596" alt="plugin search" src="https://github.com/user-attachments/assets/41ab7651-6a72-4ade-8c63-5a811ce48626" />

The first result should be a plugin called "ImportExportTools NG". Install it with the big green "Add to Thunderbird" button, and then "Add" at the permission window that pops up in the top right. You can "X" out of the help menu that pops up when installation is complete, which should return you to the home screen. Now set aside Thunderbird, because it's time to get some Usenet newsgroups.
<img width="920" height="596" alt="plugin results copy" src="https://github.com/user-attachments/assets/3a5eb03f-b087-4f56-9eae-11ee71fa4dab" />
<img width="920" height="596" alt="plugin install" src="https://github.com/user-attachments/assets/3393b2f6-9f6d-4bfc-8244-c35ed75c8bb5" />

# IMPORTING A NEWSGROUP

Now that Thunderbird is set up, its time to download some newsgroups. Put Thunderbird aside for a moment, and open the TUNIC application. Fill out the "Newsgroup Name" field with the newsgroup you wish to download.

<img width="712" height="340" alt="tunic home" src="https://github.com/user-attachments/assets/7a273bab-f3ea-4422-8096-e61d9c38050d" />

If you're unsure if your chosen newsgroup has been archived, press the "Verify" button to double check and get a file size.

<img width="712" height="340" alt="tunic verified" src="https://github.com/user-attachments/assets/6d784bf1-3edd-49c9-a137-4667b8b7b5a0" />

Next, click browse to select an output file. It should be in the MBOX format.
<img width="712" height="340" alt="tunic with file" src="https://github.com/user-attachments/assets/b1debadd-9f6e-4103-92c2-380d3b2ca5c7" />

Once both of these fields are populated, the "Download" button will activate. Make sure "Fix dates" is checked (required for Thunderbird), and then press Download.
<img width="712" height="340" alt="tunic ready" src="https://github.com/user-attachments/assets/fc2cf80e-168d-418d-94cd-fda87f2de801" />

After about a minute, the download will finish, indicated by TUNIC reporting "Done."
<img width="712" height="340" alt="tunic done" src="https://github.com/user-attachments/assets/332e5111-a6db-4d4b-a7f6-0d4d7a99f25e" />

Now that you've got an MBOX file, it's time to import it into Thunderbird. Close TUNIC and switch back to Thunderbird, and press the envelope button in the top left corner to return to the home screen. Next, right click "Local Folders", then select "ImportExportToolsNG", "Import mbox Files", and "Individual mbox Files". When the file picker pops up, select your MBOX file.
<img width="1259" height="969" alt="go home" src="https://github.com/user-attachments/assets/a471310b-716d-48d1-8ab1-e4c8df0ea61a" />
<img width="1149" height="861" alt="import mbox" src="https://github.com/user-attachments/assets/40589a28-e942-4c0a-9274-739a4616959c" />

The import process will start. It will take about 90 seconds, can can be monitored in the bottom left corner of the screen.

<img width="316" height="50" alt="process" src="https://github.com/user-attachments/assets/ad06f0dd-c9d1-4351-b926-559ce201af9a" />

Once the import has finished, the newsgroup is ready to browse. Just click the name of the MBOX, and every single post will begin to load in.
<img width="1259" height="969" alt="finished" src="https://github.com/user-attachments/assets/e3f9cb86-3f11-4c10-8d6b-01c292c5ed66" />
