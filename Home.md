Welcome to the renkuos-macbook wiki!

I decided after months of trying to move some code over to Haiku x86-64 from Arm64 that I did not have the time or enough skills. I decided to use Claude to assist me in being able to use my 2017 MacBook for Haiku/RenkuOS.

   With that purpose in mind I have been successful in getting Mac to boot into RenkuOS and Haiku for that matter with all cores running, full SPI drivers for Trackpad and Keyboard including usable media keys, Full sound including Microphone, although it records low as reported by others, and recently have full webcam usage, albeit user needs to download Apples FaceTimeHD firmware, instructions will be posted once I get the code post around Thanksgiving.
   WiFi is next on my agenda and then smaller missed devices. 
I also plan to make as many drivers work on a default installation of Haiku, no touching the base code with AI. Currently the SPI driver works as an install on Haiku nightlies.

This should work on all 2017 or earlier with similar components except Trackpad due to dimensions needing to be put in the code. Once I release everything I ask for users whose trackpads do not work due to size send model information and syslog so I can get them entered and running. Keyboards without real function keys may vomit also, undetermined as of right now.