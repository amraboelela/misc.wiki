Parent page: [[Home]]

* Combine mpg or avi files

        cat file1.mpg file2.mpg file3.mpg... > filename.mpg
        cat b1.avi b2.avi b3.avi b4.avi b5.avi b6.avi b7.avi > bloodspell.avi
        cat *.avi > out.avi

* Then run this command to reindex the file

        mencoder -forceidx -oac copy -ovc copy infile.avi -o outfile.avi

* Combine avi or flv files:

        mencoder -forceidx -ovc copy -oac pcm -o night-recitation.flv Korsi-3.flv 3-Qol.flv

* Cut mp3 file:

        /sounds$ ffmpeg -i AzaanMadina.mp3 -t 220 -acodec copy out.mp3

* Comvert avi to mp4:

        $ ffmpeg -i YogiBear.avi -vb 750k -s 432x336 YogiBear.mp4
        $ ffmpeg -i YogiBear.avi -vb 1029.8k -s 640x352 YogiBear2.mp4
        $ ffmpeg -i HomeAlone.avi -vb 805.5k -s 576x320 HomeAlone.mp4


