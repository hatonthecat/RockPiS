# RockPiS

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/fc5047bd-95ab-4b85-bc0a-28ca278019a1)

---
10/15/2023
---

testing my pre-2022 [RockPi S](https://wiki.radxa.com/RockpiS) 

~~which may require Linux &lt;5.x~~

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/4ecfd7b2-407d-4e63-b946-d887a9b0acc5)

from: https://wiki.radxa.com/RockpiS/hardware/models

I have the RS308-D2 (256MB)- I plan to use Ethernet & SSH once it is set up but the first image I installed was actually a non-legacy version that is unsupported for RockPi S (debian bullseye kde b37), as I purchased mine in 2020. 

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/415344ea-0b5a-4e18-93e4-1e4945c62dd5)


Edit: my first install with B37 actually did post a blue light (activity), although I was not able to get an IP address when connected to the Ethernet. The legacy version did not boot at all (just a green power led), thus it is possible that I can try the newer kernel if it has been updated.  

I also read that some of the newer images have a different bootloader, and I am not yet able to see if it can load the OS. Since the board I am using doesn't have any onboard NAND flash, ~~I wasn't planning on installing the OS anyways, but~~ I may use the uSD card as a live-boot (and possibly remove it if loading an OS running in RAM) for something that can run in less than 256MB. My tests on the Raspberry Pi Zero v1.3 (not the 2W with a-53s) show that Raspup can boot from RAM using less than 512MB- and when idling uses around 100MB:

These videos were made last year that show the relative performance, showing that there would be enough room to run on 256MB:

https://www.youtube.com/watch?v=MMFIzx3Cm9Q

https://www.youtube.com/watch?v=inho4odu5gw

-----

https://xogium.performanceservers.nl/archive/rockpi-s/

https://forum.radxa.com/t/rock-pi-s-linux-images-not-booting/17032

Currently setting up adb: https://wiki.radxa.com/Rock/windows_adb

https://wiki.radxa.com/RockpiS/getting_started

https://wiki.radxa.com/RockpiS/hardware

https://www.oracle.com/java/technologies/downloads/#jdk21-windows

https://wiki.kobol.io/helios64/maskrom

https://www.thanassis.space/rockpis.html

https://nobytes.blogspot.com/2019/09/how-to-set-up-rock-pi-s.html

https://www.perl.com/article/the-rock-pi-s-or-how-to-get-gpio-input-without-a-library/

https://wiki.radxa.com/RockpiS/downloads

https://armbian.lv.auroradev.org/archive/rockpi-s/archive/

https://github.com/radxa-build/rock-pi-s/releases/tag/20220801-0043

https://github.com/radxa/rock-pi-s-images-released/releases (4.4x)

https://wiki.radxa.com/RockpiS/hardware/revisions

Found an image with Xfce pre-installed; ~~figured this should be easy enough to VNC into. May install a minimal build later on.~~

997 MB Sep 24, 2021: https://github.com/radxa/rock-pi-s-images-released/releases/download/rock-pi-s-v20210924/shajin_debian_buster_xfce4_arm64_20210924_0444-gpt.img.gz (<-did not work)

https://www.armbian.com/rockpi-s/#kernels-archive-all 

https://forum.radxa.com/t/vnc-server-chromium-gimp-etc/4466

https://github.com/t2age/RPS/tree/master/vnc

Armbian 22.08 Trunk Focal 5.15.58 Jul 31, 2022 https://github.com/radxa-build/rock-pi-s/releases/tag/20220801-0043 

https://forum.armbian.com/forum/200-rock-pi-s/ 

https://forum.radxa.com/c/rockpiS

(https://github.com/radxa-build/rock-pi-s/releases/download/20220801-0043/Armbian_22.08.0-trunk_Rockpi-s_focal_current_5.15.58_xfce_desktop.img.xz)https://github.com/radxa-build/rock-pi-s/releases/download/20220801-0043/Armbian_22.08.0-trunk_Rockpi-s_focal_current_5.15.58_xfce_desktop.img.xz (688MB) (takes up ~5.6GB on 8GB uSD card, flashed with Balena Etcher) Blue blinking LED and...I got an IP address:

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/17d1bdb5-ce7b-4181-8642-e0e164e23a73)

Now going to try SSH.

Putty did not work, yet.

Got a ping though

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/02407329-0c85-4e5c-ae98-5dc0121c59aa)

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/3042efc9-6737-4891-999d-e3761b69c537)

It's possible VNC isn't installed on Armbian. Will have to try the adb method. I had already installed Java and the Android SDK but I probably missed a directory or creating the "special folder" and ini files, since it didn't work the last time. (assuming this method lets me remote in). Could be Access Control. Might not be rock@rockpis.local but debian 

https://wiki.radxa.com/RockpiS/ssh I was able to ssh rock@192.168.1.25 and got 

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/1a3ad5d7-7627-4a3f-92a9-a62604341ab1)

but when I typed the password rock it said denied. 

Back to PuTTY:

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/0f54f65a-973a-4071-9f06-2326bf0ff5ae)

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/e53a3b92-cf70-4efb-9ab6-bf2b84bf8ae0)

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/64cf6ea9-9835-4c4f-b24d-1dfd5935f66d)

----
10/16/2023
----

10:39PM

I read DietPi has DropBear SSH already installed, and the Debian Bookworm image is only 129MB, so I am going to reimage the uSD with DietPi instead. Perhaps I will be able to use the login, provided this image works with the older RK3308. The purpose of this is to just run/test a SSH/VNC anyways, intially at least.

https://dietpi.com/docs/install/

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/3d36bc30-42d7-4953-85a8-74c6a6650aa0)

Next update may be in an hour or so.

The uncompressed size is 941MB. Might even fit on a 1GB card.

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/909db3eb-d9c5-4ea9-b5c8-7f1206acd71f)

10:51PM I got the blue light to blink in sequence.

Also found a benchmark
https://dietpi.com/survey/#benchmark

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/dcefc084-79fd-450b-9d3e-5a108a07469b)


![image](https://github.com/hatonthecat/RockPiS/assets/76194453/acdfedc4-325d-419e-b9b7-9fea6077640d)

PuTTY was able to login using the DietPi instructions (#4- username: root, pw: dietpi

As it was trying to update packages it ran into an apt-get error (at the bottom of this screenshot before a blue menu appears:

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/24da0da5-c14c-4877-8a93-b714c5989a2a)

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/125a31e6-8d0e-4bc9-955e-b86fd0660ebc)

Attempt #2: https://www.youtube.com/watch?v=dFmKf0A0jK8

There is an important step that I overlooked (although the survey step is after the installation):

 ![image](https://github.com/hatonthecat/RockPiS/assets/76194453/e5a185f2-5304-49bd-8b90-3492c2753426)

In Step 4, there is a dropdown tutorial:
https://dietpi.com/docs/install/

It suggests the local install should be done since this is a headless install, and I may need to run some specific commands for this. It may be a while before my next update until I determine what I should run. 

Sent a bug report
![image](https://github.com/hatonthecat/RockPiS/assets/76194453/35c82172-efe5-402f-b7f9-56bb4401c2ee)

https://github.com/MichaIng/DietPi

---
5:50AM
---
Got Diet Pi install finalized, and, htop running:

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/d64d5291-338f-4506-a5a0-c46bc0f75dd1)

cpu info:

![image](https://github.com/hatonthecat/RockPiS/assets/76194453/6fbdb9ee-25cb-4cfe-88ae-b36e9d92f628)

Video of htop and cpu info: https://youtu.be/-dD84AaBrh8?feature=shared

Full Install (videos 4-6) https://www.youtube.com/watch?v=jv35s1LCADI

Part of Playlist https://www.youtube.com/watch?v=dFmKf0A0jK8&list=PLKvMTg3KKwP2Iy7gcRMd1MY0651N_3HQ_ 

12-19-2026 Installing Armbian to test X11 forwarding
--

https://armbian.com/boards/rockpi-s Installed this as it supported wireless drivers a bit better than DietPi. DietPi recognized the adapter and could see SSIDs, but not connect. Setting up the X11 forwarding can be a little tricky. The Windows/Linux ports have to be open so that it can accept the X11, but there are several steps. Still haven't gotten there yet.
<img width="803" height="1263" alt="image" src="https://github.com/user-attachments/assets/db8aef11-dcec-4607-900b-3933ac28e843" />

https://unix.stackexchange.com/questions/607936/cant-x11-forward-through-ssh-unable-to-open-x-display

I also installed i3wm and hyprland. which are available via armbian-config. fltk and flwm were installed but didn't load.

https://github.com/user-attachments/assets/2f0bdec9-d976-4805-b014-ec65aa75287d

xinit can be installed instead of lightdm 

"(Optional) If you prefer to skip a login manager and start i3 manually from the console with startx, omit lightdm above, install xinit, and add exec i3 to ~/.xinitrc." (Gemini)

7:01pm
--

So, actually, the X server doesn't have to be installed on the RockPi S. Only the device receiving the data from the CPU. While I had doubts about this, it's a silly way to think about server and clients. 

It's kind of like how in baseball batters may be on the bases, but are in different positions when their team is pitching. "[Who's on First](https://en.wikipedia.org/wiki/Who's_on_First%3F)?" A Catcher in the Rye's on First...

The Xserver is on the Client's base, and the Client is the Catcher. The 1st baseman who hits a homerun also passes home base. Too much confusion.There's likely an illustration that makes it simpler to understand.

https://goteleport.com/blog/x11-forwarding/

"In this model, an X client application can form a connection to an X server to communicate with the X server's devices through graphical primitives. The important thing to remember is that in most scenarios, an X server runs on the user's machine, while an X client runs on the remote machine.

X11 was designed to be network transparent, so that X servers and X clients can communicate over local and remote networks in the same way. This is done by linking an X server to an exposed tcp address rather than the default localhost or unix socket."

So when I install i3, or FLWM, am I really installing the X Client, or if I have Cygwin/Linux on the receiving "server," then what is the base windowing data ("primitives") that is being generated and sent? Apparently Xauth provides the permission. Beyond that, who knows.

https://unix.stackexchange.com/questions/326768/what-x-server-requirements-are-associated-with-x11-forwarding

It'd be far simpler if it used the National League Designated Hitter nomenclature pre-2022:
https://www.mlb.com/glossary/rules/designated-hitter-rule

A pitcher sends the ball (X display creates graphics). the Catcher receives it. There are three figures in the analogy, so it might be confusing. But The pitcher always throws the ball. The batter always swings (unless they're trying to walk).

The catcher always catches.

X Pitcher (is what the heavy renderer should be called, not the X Client)

X Catcher (is what should be the X Server) One also receives the display data fast- like triangles from GPUs. So the analogy makes sense. The batter isn't really relevant, unless you count yourself and how often you blink ;)

"Designated Hitter Rule
Definition
The designated hitter rule allows teams to use another player to bat in place of the pitcher. Because the pitcher is still part of the team's nine defensive players, the designated hitter -- or "DH" -- does not take the field on defense.

The rule was adopted by the American League in 1973, while pitchers continued to hit in games played at National League parks. The designated hitter was adopted by the National League as part of the 2022-26 collective bargaining agreement.

The DH must be selected prior to the game, and that selected hitter must come to bat at least one time -- unless the opposing team changes pitchers prior to that point. A team that chooses not to select a DH prior to a game is barred from using a DH for the rest of that game. A player who enters the game in place of the DH -- either as a pinch-hitter or a pinch-runner -- becomes the DH in his team's lineup thereafter.

If a player serving as the DH is later used on defense, he continues to bat in his same lineup spot. But for the rest of the game, his team cannot use a DH to bat in place of the pitcher. A team is also barred from using a DH for the rest of the game if the pitcher moves from the mound to another defensive position, a player pinch-hits for any other player and then becomes the pitcher, or the current pitcher pinch-hits or pinch-runs for the DH.

The DH rule was amended prior to the 2022 season to afford additional flexibility to starting pitchers who bat for themselves. Such a player is considered two separate people for the purposes of the DH rule. If the player is replaced as the pitcher, he can continue as the DH, and if the DH is replaced, he can continue as the pitcher (but can no longer bat for himself)." I remember it when the NL pitcher was their own DH. not that that matters.

9:56PM
--

I got it to work!

<img width="1366" height="768" alt="Screenshot_20261219_214620-1" src="https://github.com/user-attachments/assets/38a0441c-7b54-4ae7-9f2c-5dcfbd692d3e" />

I used sudo nano to edit the ssh and sshd files to enable X11 forwarding. I also had to install OpenSSH as the sshd file was empty. I installed Mesa and Xauth on the RockPi. 

Also, you may get this error: "Missing privilege separation directory: /run/sshd"

so it creates a temp file so there's no thread locking or something.

Gemini helped (summaries, not code. I hadn't disabled Search Engine AI in my browser, but you can use the Konami code if you prefer no AI in your browser https://udm14.com/)

"Running glxgears over SSH X11 forwarding requires enabling X11 forwarding on both ends and configuring indirect OpenGL rendering (IGLX), as modern X servers often disable remote 3D acceleration by default.

1. Basic Setup & Execution

• Install the utility on the remote host. Ensure mesa-utils is installed on the remote Linux machine (sudo apt install mesa-utils on Debian/Ubuntu, or sudo dnf install glx-utils on RHEL/Fedora).
• Enable X11 forwarding on the server. Verify that /etc/ssh/sshd_config on the remote host contains X11Forwarding yes (and X11UseLocalhost yes), then restart the SSH daemon if you make changes.
• Run an X server on your local machine. Linux desktop users usually have X11 or Xwayland running automatically, macOS users need XQuartz, and Windows users need an X server like VcXsrv or MobaXterm.
• Connect with trusted X11 forwarding. OpenGL applications typically require the -Y flag (trusted forwarding) rather than -X to avoid MIT-MAGIC-COOKIE security extension blocks:bash
ssh -Y username@remote_host
glxgears
Use code with caution.

2. Common Troubleshooting Fixes

Because glxgears relies on GLX to pass 3D rendering commands over the network to your local GPU, it frequently fails or freezes without specific adjustments:
• macOS (XQuartz) black window or Error: couldn't get an RGB, Double-buffered visual. Indirect GLX is disabled by default in modern XQuartz versions. Run this command in your local macOS terminal, then completely restart XQuartz:bash
defaults write org.macosforge.xquartz.X11 enable_iglx -bool true
Use code with caution.
• Linux local Xorg BadValue or GLX context errors. Modern Linux Xorg servers also disable indirect GLX by default. Launch your local X server with the +iglx flag, or force software rendering on the remote host before running glxgears:bash
LIBGL_ALWAYS_SOFTWARE=1 glxgears
Use code with caution.
• NVIDIA driver conflicts on the remote host. If the remote server has proprietary NVIDIA drivers installed, glxgears may try to use NVIDIA's local libGLX instead of Mesa's indirect forwarding library, resulting in frozen gears or GLXUnsupportedPrivateRequest errors. Force Mesa rendering for the session using environment variables:bash
__GLX_VENDOR_LIBRARY_NAME=mesa LIBGL_ALWAYS_INDIRECT=1 glxgears
Use code with caution.
• High-performance 3D alternative. Standard X11 forwarding sends raw OpenGL calls over the network, which is slow for real workloads. For heavy 3D applications, use VirtualGL to render graphics on the remote GPU and stream only the compressed frames to your client."

Also the glxgears window  can be shrunk without using compression to boost fps- (it scales):

<img width="450" height="225" alt="Screenshot_20261219_215458" src="https://github.com/user-attachments/assets/a2fe58b9-3a5f-4e28-b739-1877b037699f" />



https://github.com/user-attachments/assets/adcfc59a-e08a-4225-965a-3b916005986d

May try VirtualGL next

12-20-2026
--

The main point of the test was to see whether it could render something similar to a window manager, since I was curious if the Quark could run Windows 95/XP and render it too. That test, back in June (https://github.com/hatonthecat/Intel-Galileo-board-tests#6-23-2026), was unsuccessful because I was barely able to get a Debian spin to boot the board. Downloading packages from repositories with links/addresses that haven't bitrot is entirely a different undertaking. But I haven't estimated the difference between a lightweight window manager like i3 and the amount of memory and cpu cycles it takes to run GLX gears. I am guessing the gears uses a little more, but not 100% sure.. It's probably running a lot more of a specific type of shader, whereas the 2D rendering seems to have various size polygons. I suppose another test could be to test Vulkan, or at least a subset, although the point of the test was to run a smooth window manager, even if little more than a higher res block text, rather than GPU intensive support.

https://github.com/KhronosGroup/VulkanSC-Emulation
https://www.ab4d.com/SharpEngine/using-vulkan-in-virtual-machine-mesa-llvmpipe.aspx

12-22-2026
--
Ensure running OpenSSH 10.0+ or disable ObscureKeystrokeTiming from OpenSSH 9.5-9.9 because it will decrease the speed of X11 forwarding. I got 5x the speed of glxgears today after updating to OpenSSH 10.2 on the RockPi S, or it detected the X11 from the recent session 2 days ago and took effect on the first try, but I added it to the config file anyways. Before it was 2-3fps, and on the default window it was now 17fps. Shrinking it further scaled to 49fps.

https://www.serice.net/ObscureKeystrokeTiming.html Thanks to @RobLandley for that. https://mstdn.jp/@landley/117346928248177655

<img width="732" height="334" alt="glxgears after updating ssh config" src="https://github.com/user-attachments/assets/78593c3f-2ca3-4d8d-a721-9eb1bb22e0f0" />

<img width="1030" height="614" alt="image" src="https://github.com/user-attachments/assets/dda8f7a8-7b44-44d3-85f5-72664acdbf19" />

12-28-2026
--

glmark2 installed and tested with OpenSSH 10.2

Avg fps: 3-5

https://github.com/user-attachments/assets/f147c04a-2a97-40d0-b237-1bf920b3b2d0

There is also a 60fps version in lower resolution in the attachments, but it's blurry because my i3 2350m's QuickSync h.264 encoder is a little slow to render 60fps (it can, but it sometimes crashes while recording 3D render or video playback too)

12-30-2026 Xorg, Xeyes, Geany & Abiword
--

It's also possible to run interactive programs that require a mouse, and while I'ven't been able to load a window manager such as i3, or FLWM, I was able to run individual X programs other than GLXgears and glmark2.

I installed FLWM but got an error when I tried to load x, so I forgot I needed X.org too. But there was an error when that tried to load, even though it claimed a window manager session was already running. So it's possible it installed but wasn't forwarding it properly.

Xeyes and Geany were the first to react to my mouse input _within_ the window (this excludes the window resizing which I had already completed on previous 3D tests).

Geany loaded nicely, and I was able to save a document to the microSD, which also stored the ArmbianOS on the RockPiS. It's an 8GB drive, with around 4.6GB left (this is after installing X.org, flwm, Geany and AbiWord, which use very little space (less than 300MB in all.

Abiword also ran well (3.0+), and uses around 20MB of RAM. I was able to push the limits of the program by creating page breaks- holding it down worked until page 760 or so, then I had to press it manually til I reached 1000, then stopped trying to add more, but copy and pasted full page text to see how much more RAM it used (around 3MB for several pages, although I can't imagine how much several hundred pages of copy pasting will use). You can also run multiple windows and programs, by pressing New Tab in the Terminal and logging in again (although there might be another way to do that too). I also tried to connect a USB hub to the single USB port on the RockPi, to see if it would recognize my mouse (because I also had a USB wifi adapter which I believed would download packages faster than via SSH through my host PC), and unfortunately did not see any input or device recognition, although it would power the light on the optical mouse. So controlling the programs only seems to work from the SSH window (this is possibly a security measure and likely there is a way to enable dual inputs, or the mouse wasn't recognized if it is not plug and play ready after bootup)

In all, it makes efficient use of the 256MB RAM, with plenty of headroom. I am hesitant to try heavier programs like LibreOffice, which I don't think would be a good pair with this, nor would a modern browser. It is possible, to run something like Netsurf quite easily, I reckon. Even larger browsers could even stream video, but you can also use something like GTKpipeviewer for that.


<img width="1366" height="768" alt="Screenshot 2026-12-30 02-17-51 445" src="https://github.com/user-attachments/assets/a7ef96f8-c7bb-4a6f-be77-dd0d4b9eb55e" />


<img width="1366" height="768" alt="Screenshot 2026-12-30 02-17-18 568" src="https://github.com/user-attachments/assets/f2305b22-269a-4675-a359-5f6de238ea29" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-46-20 170" src="https://github.com/user-attachments/assets/a6b0bae1-6ffa-4316-ae0a-e00683e266ec" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-47-08 361" src="https://github.com/user-attachments/assets/0c3545c2-df0b-4847-80bf-b0e3157323f2" />

Geany uses only around 5MB of RAM (although this is at a minimum):

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-48-27 683" src="https://github.com/user-attachments/assets/a2477191-1bc9-44c9-84a0-14810e5bd3af" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-50-26 748" src="https://github.com/user-attachments/assets/5fead2c3-2b6d-472f-b80c-db056ab761b5" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-51-10 913" src="https://github.com/user-attachments/assets/fd720e0d-eb5c-45bc-a2c0-7911d482835f" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-53-42 995" src="https://github.com/user-attachments/assets/bc0bf251-ad86-4a6b-8302-b2df50e44fdd" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 02-54-14 379" src="https://github.com/user-attachments/assets/2826f7a0-f7b5-4dc6-97c5-2c21dc224e85" />


(just a system info of the host screenshot)

<img width="1366" height="768" alt="Screenshot 2026-12-26 22-13-48 981" src="https://github.com/user-attachments/assets/31d2aa23-ca45-49ac-9ddf-a081eff927ec" />

<img width="1366" height="768" alt="Screenshot 2026-12-30 03-45-38 784" src="https://github.com/user-attachments/assets/a07f1941-7544-4c00-909f-c7d4c83fad0c" />

Actual usage at 1000 pages plus text was around 132MB/215MB (I imagine 41MB of RAM is reserved for features such as video memory, which curiously is around the same amount needed by some newer VirtualBox emulators), but this amount was reserved even before X.org was installed. Possible Rockchip firmware, or VideoCore IV-like binary blob?

X.org errors:

this is the actual error I get when I try to start X

<img width="1366" height="768" alt="Screenshot 2026-12-30 03-55-43 398" src="https://github.com/user-attachments/assets/c8de3c37-ea42-4136-ae66-59ba250dd5a3" />

This is assuming it will boot flwm or something, but rather than installing a login manager, such as lightDM, or even GNOME DM, I might just set this aside because it's not a priority. I might return to it at a later time. Since I already have a window manager on the host, it already is a virtual screen which allows resizing even to full screen, such as AbiWord, without any slowdowns in performance. There is also software that can render it on the host PC, rather than the client (RockPi), such as VirtualGL, but this does not appear to be necessary on the bandwidth sufficient LAN I am using: https://virtualgl.org/About/Background. Armbian-config also allows an option to install i3 and other desktop environments, but the smallest packages- i3 and xfce minimal, required around 400MB-500MB of disc space, and there were errors when it tried to reach the repositories. So I might just postpone that until I find a solution. Since the RockChip processor is a quad core- it could be utilized for various other programs, like a server, and of course doesn't need a GUI. But it's an interesting test that I think doesn't get enough examination- perhaps these kinds of tests can help chipmakers like RISC-V SBCs from guestimating what kind of apps can run in 128M of RAM...That said, a smaller, older custom kernel might be better optimized for something like Abiword- it's likely the Armbian OS has a lot of other drivers that aren't needed, but the fact that it could find my LAN and Wifi adapter made it a little easier to run. I am also confident AbiWord could run on less than 128MB with a few optimizations- it is likely it only reached 133MB because of additional packages in Armbian that weren't strictly needed-like systemd, journald, plus 1000 page files can be split into 2 or 3 files :)

To confirm SysVinit runs with far less RAM- some quotes are around 80MB-140MB less, however this likely has to do with implementation, and the htop displayed around 28MB per process - journald, systemd, timesyncd and logind, although containerd was the only one using around 7% of the RAM, whereas the other ones stated reserved memory and around 1.4% of RAM usage.

<img width="1366" height="768" alt="Screenshot 2026-12-30 04-14-36 588" src="https://github.com/user-attachments/assets/c7cef85f-e69c-4431-a1d1-708f3e4ab005" />


https://people.debian.org/~stapelberg/2013/06/09/systemd-bloat.html


Browsers
--

I was able to get Falkon, Epiphany and QuteBrowser to load, along with Dillo, although the latter supports http only unless you run the additional scripts. Most are too memory intensive, even though they do not reach the 200MB level of usage with swap space.

<img width="1366" height="768" alt="Screenshot 2026-12-30 05-21-36 964" src="https://github.com/user-attachments/assets/e5c9bde1-f31e-44b0-8f25-bf796ce5b812" />

xterm news /talks
--

https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color



https://news.ycombinator.com/item?id=51118740

TUI/lightweight gui login managers
--

https://github.com/tuigreet/tuigreet (found from : https://hoopsnake.rya.nc/dashboard/)
https://git.sr.ht/~kennylevinsen/greetd

"greetd
greetd is a minimal and flexible login manager daemon that makes no assumptions about what you want to launch.

Use gtkgreet to launch sway if you want a fully graphical session, or use agreety to launch a shell if you want a drop-in replacement for agetty(8) and login(1)."

My Hoopsnake report using VTE: https://hoopsnake.rya.nc/r/K2tgbdnn99PQ/ (partially redacted)

https://www.linuxfromscratch.org/blfs/view/svn/gnome/vte.html

fvwm1, 2 & 3
--

 fvwm-1.24r https://github.com/fvwmorg/fvwm1  https://en.wikipedia.org/wiki/FVWM 1.24

 "Many Linux distributions, as a result, distributed both fvwm-1.24r and later releases of FVWM as separate programs. As of 2009, fvwm-1.24r still compiles and runs on a modern Linux system without any problems. A small number of users continue to use the older FVWM release. In late 1998 the office of FVWM maintainer was abolished and a group of volunteers conducted further development." Added as a placeholder to test varius X window managers that do not support OpenGL (SSE2/SIMD instructions- for Galileo board, or if SIMD is to be used for other instructions)

https://github.com/fvwmorg/fvwm

 https://github.com/fvwmorg/fvwm3 
  
 
