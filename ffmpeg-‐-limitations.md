Although I might get more heavily into Bash, its main purpose is as a platform for ffmpeg

# ffmpeg directions

[04.2024] 
Been away from this for a while. Main goal right now is a script to create a slideshow of photos from a given day. Recent trips to France and a treehouse are a good incentive to get something in place.

I had previously (2023) focussed on video files as input. For that, I had used Python as a wrapper around ffmpeg. But just because I feel like it, this time I am trying native ffmpeg in bash, and focussing on still images as input. Hence the slideshow. I'm doing my bash work in WSL (Ubuntu), but hopefully any bash work is entirely portable from there, say to Mark's Mac, if I choose to.

Given some earlier one-liners in ffmpeg/bash, I had figured that it would be super-easy to get a result. Well, as ever, it has been very much 80/20. Right now [21.04.2024], [text_on_images.sh](https://github.com/aadennis/BashScripts/blob/main/ffmpeg/bash_cmds/text_on_images.sh) is my crowning glory. 
From the comments for that script: 

`Given a folder containing a set of image files,create a copy of those files (same name but different folder), only adding the filename and datestamp of each file as an overlay on the images.`

This is an example of a single image:

![image](https://github.com/aadennis/BashScripts/assets/11707983/3cc78349-cb8f-4b36-9b0a-fc96fa977370)

Note the blurry text top left:

![image](https://github.com/aadennis/BashScripts/assets/11707983/e81dc6e9-f9a8-4901-947f-abe4008caf77)

Now I can join the files together to create a single mpeg file that, for each image in the slideshow, will last for 3 seconds per image, and show the filename and datestamp of each images file.


The command for that is:   
`ffmpeg`  
`-loop 1` a single   
`-pattern_type glob`  
`-i`  (path to jpg file)  
`t 3 (duration of output video in seconds)   
`-c:v libx264`  
`-pix_fmt yuv420p`  
`-r 25 `   (fps / frames per second) 
`outfile.mp4 (no switch for this?)`  

Then this script (yeah, yeah), creates a 3 second video from 1 image file...


![image](https://github.com/aadennis/BashScripts/assets/11707983/675d579b-10ff-43cc-92ef-e70b58f9e50b)


and this one creates a video from a wildcard find:

The command for that is:   
`ffmpeg`  
`-framerate 1/3 (says image plays at 1 third of its normal speed. ie 1 second -> 3 seconds)`  
`-pattern_type glob`  
`-i "$fileset" (e.g. "test_artifacts/demo*.JPG")`  
`-c:v libx264`  
`-r 30 `  
`-pix_fmt yuv420p`  
`outfile.mp4 (no switch for this?)`  


![image](https://github.com/aadennis/BashScripts/assets/11707983/702cc204-7990-4bbd-87d1-c6b4a50288ae)


