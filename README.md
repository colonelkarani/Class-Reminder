#### What is it?


- Class Reminder is a tiny Windows app. 
- You save your meeting links (Zoom, for example) and tell it WHEN each meeting happens. 
- At that time it opens the link in your browser for you. 
- The link then opens the zoom app, which you already have installed.
 

Think of it as an alarm clock that also clicks the link for you.

It's free.

It was **not made for skipping classes**. This is horrendous. Skipping classes without reviewing them is bad for you, your future clients, whoever pays your school fees and whoever will benefit from your income in the future (family, friends, charities etc)

#### What it does not do

- It does NOT record anything.

- It does NOT collect your data or send anything over the internet.

- Everything stays on your own computer.


### Setup and installation

###### Requirements

1. Windows PC or laptop
2. Zoom already installed and logged in

#### Step 1

If you plan to use this regularly you need to keep your laptop on at all times for the software to work. Or at least keep it on until your next meeting. This doesn't mean you have to move your mouse everytime, there are windows settings for that

Go to settings on your laptop then system

![Screenshot](Info/Pasted image 20261209112159.png)

Click power and battery

![Screenshot](Info/Pasted image 20261209112340.png)

Then screen, sleep and hibernate timeouts

![Screenshot](Info/Pasted image 20261209112440.png)

Here you can set it however you like. For example this is the setup I use. Yours may be set to 5 minutes, change it to 5 hours or time until your next meeting

![Screenshot](Info/Pasted image 20261209112834.png)

You also need your laptop to be plugged in and an internet connection already on. 
If you have a modern laptop (Windows 10/11) or one made after the stone age, this will not affect your battery health . 

https://www.hp.com/my-en/tech-takes/laptops/explainer/is-it-bad-to-leave-laptop-plugged-in.html

Machines were made to make our lives easier, let them do their job.
#### Step 2

Download the classreminder.exe into your desktop or into a specific folder. 

Having a dedicated folder for this is better since it stores the meeting links into a "notebook" called meetings.json which will be created upon your first run.

This may trigger Windows defender or Smart screen since I cannot be bothered paying for a certificate for this software(too expensive).

click **More info → Run anyway

![[Pasted image 20261209122235.png]]
##### If you do not trust me ... (skip this part if you do)

You may think I'm a creep just here to steal your data or use your machine to mine crypto, which is totally fair.

The source code is in a file written classreminder.py

Feed the source code into any AI, even snapchat ai can do this and ask it if its malware or doing any malicious activity.

To make sure the source code is actually the one used in compilation, you can compile it yourself 
1. using online tools

![Screenshot](Info/Pasted image 20261209114404.png)

2. Install python yourself and compile the program, or run it natively


#### Step 3 (final step)

You should see  a window like this after downloading the executable

![Screenshot](Info/Pasted image 20261209115322.png)

Add your meetings there, time in 24hrs system, link and days when the meeting happens

![Screenshot](Info/Pasted image 20261209115540.png)

Click add and then open now to test. 
It uses your default browser to open the link

If this is your first time using zoom,  you'll see this popup but for zoom instead of powerpoint. 
YOU NEED TO HAVE ZOOM ALREADY INSTALLED AND LOGGED IN (this will make sure it logs in with you name and default settings - microphone off and camera off)

IMPORTANT : Click always allow to open zoom so that it can fully automate the workflow

![Screenshot](Info/Pasted image 20261209120042.png)

#### Conclusion

  - You have now fully automated opening zoom meetings
  - The app is a silent runner in the background, dont close it.
  - There are already other alternatives for this, but the alternatives are too technical 
  - I repeat , I do not condone skipping classes
  - Contact me if there are any issues

| Resource         | Roughly what to expect                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Memory (RAM)** | About 30-50 MB, less than a single browser tab                                                                            |
| **CPU**          | Close to 0%. It wakes once a second to compare the clock with your meetings, which takes a tiny fraction of a millisecond |
| **Disk**         | The `.exe` is around 10-15 MB because it bundles Python and Tkinter. `meetings.json` is a few KB                          |
| **Network**      | None. It never connects to the internet itself. Only your browser does, when it opens a link                              |
| **Battery**      | Negligible                                                                                                                |

**Minimum PC:** any Windows 10 or 11 machine that can run a browser and Zoom will run this without trouble.

--- 

 ~ Made By VK, enjoy ~ 
