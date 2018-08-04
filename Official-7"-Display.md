# Official 7" Display Settings

Edit the following in the config.txt file and remember to uncomment them by removing the # -

sudo nano /boot/Config.txt 

disable_overscan=1

framebuffer_Width=1280

framebuffer_height=720

framebuffer_aspect=-1 (Thats = minus one)

Add these to the bottom of the file if they aren't already there...

gpu_mem=128

lcd_rotate=2 (only need this if your using an official style case)