**This is for first Install if never did FFXI before**

Download and run the installation files located at [Installer](https://drive.google.com/file/d/193dRJvc9OeaB1E5zVd5VepdQULBOl4ZB/view?usp=drive_link)


Install the following components in the install files:
* PlayOnline Viewer
* Final Fantasy XI Online

Once Installed you want to make sure POL is updated

Select “Existing User” and fill in the Member Name with whatever you want, and the PlayOnline ID and password with “123456” and save the settings.

![263190146-e97f1e67-bf65-44d7-aa34-d3e5ff9d96bf](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/e6d6a3aa-5383-44c5-9d22-01ae4561d398)

Once it saved exit PlayOnline

Next will have to patch FFXI so can be updated

[Download Patch](https://drive.google.com/file/d/1PKaLD6jhWrzRE_RIZDGRodgmalwTlMhR/view?usp=drive_link)

Extract contents and copy to your FFXI directory C:\Program Files (x86)\PlayOnline\SquareEnix\FINAL FANTASY XI or location of your FFXI is Installed

Once you get patch files copy. Open PlayOnline and click Check Files

![263190409-8f6a2873-7367-4bca-965e-a5467ef918df](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/01ccd6bc-98a7-42d4-99c7-a2dce49d6e3d)

![263191034-a3416915-b349-4be4-8cec-1f8cc685992e](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/077a7083-52df-4432-a4c3-fbaec19ad638)

Once get to check files let it run

![263191208-36cbc895-c2c4-422d-b9dc-59a8fcd2b0f3](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/b21055f8-bf7b-4536-a038-83edd2235269)

Once gets to file repair, Repair them

![263191341-ad7797bf-1d34-4da0-bd4f-1b883440857c](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/b5a078f2-158e-4b10-a9e0-1e377168cb0e)

After that you are ready to connect.

***


**Ashita**

Download [Ashita](https://www.ashitaxi.com/) 

Download [XiLoader](https://github.com/LandSandBoat/xiloader/releases/tag/v1.1.0)

Download Our Launcher [FinalSanctum](https://drive.google.com/file/d/1IFfMVmOl5afv0huHUGrgLeYgtYwnq00F/view?usp=drive_link)

NOTE: ASHITA WILL INSTALL INTO WHATEVER DIRECTORY YOU PLACE THE DOWNLOADED EXECUTABLE FROM.
So make sure place in a New Folder of location you want it

Run the executable and let it install – Ashita will automatically open after installation.

Edit the pre-existing private server entry for Final Sanctum Configuration:

Right-click on the topmost profile and select “Edit Configuration”.
Ensure the settings match the ones below:

`Configuration Name: Final Sanctum`

`File: .\\ffxi-bootmod\\xiloader.exe`

`Command: --server finalsanctum.servegame.com`

![263191841-36cda9a2-204d-4568-bbb7-20af17100596](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/012d3fa3-9ec5-4751-9460-e837ee862fd6)

Save the settings by clicking the icon at the bottom of the window.

Launch the selected profile by clicking the arrow to the right of the profile name. The boot loader window will open, where you can log in and register a new account. To create a new account, enter 2 and hit enter, then enter your username and password and confirm your password.

![263192063-e96dc7f4-3bf8-4551-97e1-21414b88438b](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/3f1aabec-09f3-4755-a648-8f58c9a068c6)

To log in, enter 1 and enter your username and password.
If you want Ashita to remember your username and password, you can put them into the Command section of the profile configuration as such:

Open Ashita
right-click on the profile name and select “Edit Configuration”
Insert the following commands to the Command section (replacing everything that’s there already: 

`--server finalsanctum.servegame.com --user ReplaceMe --password ReplaceMe`

***

**Windower**

Download [Windower](https://www.windower.net/) 

Download [XiLoader](https://github.com/LandSandBoat/xiloader/releases/tag/v1.1.0) 

Start Windower after installation.
Create a profile, highlight your new profile, and click on the pencil icon to adjust your desired settings.
Click the pin icon to create a desktop shortcut
Exit Windower
Navigate to your Windower installation folder and edit the settings.xml file with notepad

Usually C:\Program Files (x86)\Windower4

`<profile name="Final Sanctum">`

`<consolekey>Insert</consolekey>`

`<windowmode>Window</windowmode>`

`<width>1280</width>`

`<height>720</height>`

`<uiscale>1</uiscale>`

`<args>--server finalsanctum.servegame.com</args>`

`<executable>..\..\xiloader.exe</executable>`

`</profile>`

With XiLoader make sure point to location that saved 

Launch Windower with your chosen profile

The xiloader window will open, where you can log in and register a new account. To create a new account, enter 2 and hit enter, then enter your username and password and confirm your password.

![263192612-9567c89d-0d1a-4406-842c-9cc66b90ea3d](https://github.com/FinalSanctum/FinalSanctum/assets/143162186/31d655f8-3a20-4363-92b1-fb0580ca002c)

To log in, enter 1 and enter your username and password.
If you want the program to remember your username and password, you can put them into the args section of the settings.xml file as below:

`<args>--server finalsanctum.servegame.com --user ReplaceMe --password ReplaceMe</args>`

***

## If you currently have FFXI installed and on older Ver. You will need to update, cause on older ver you might experience errors, crashes. Also we keep the server updated with latest Ver from FFXI. You can use the Patch download to be able to update the client.