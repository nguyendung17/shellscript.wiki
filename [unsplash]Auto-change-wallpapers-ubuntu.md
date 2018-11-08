 `  GNU nano 2.5.3                                                         File: backgroud.sh                                                                                                                         

#!/bin/bash
a=0
while [ $a -lt 100000000000000000 ]
do

a=`expr $a + 1`

DIR="/home/nguyen.viet.dungb/Pictures/wallpapers"
cd $DIR;

wget -O "image_"$a "https://source.unsplash.com/1920x1080/?nature,water";

PIC=$(ls $DIR/* | shuf -n1)
gsettings set org.gnome.desktop.background picture-uri "file://$PIC"
sleep 10
done

`