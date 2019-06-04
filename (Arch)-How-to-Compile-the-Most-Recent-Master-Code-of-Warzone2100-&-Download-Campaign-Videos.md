# from a clean install, you can run the following commands to build Warzone2100 from source & download campaign videos directly to the correct directory:



sudo pacman -S base-devel

sudo pacman -S --noconfirm qt5-script sdl2 libtheora openal libvorbis glew physfs xorg-xrandr fribidi ttf-dejavu gdb asciidoc wkhtmltopdf gettext autoconf automake gcc ninja

git clone --depth 1 https://github.com/Warzone2100/warzone2100

cd warzone2100

git submodule update --init --recursive

cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX:PATH=~/wz/install -GNinja

cmake --build build --target install

cd

rm -rf warzone2100

wget -O ~/.local/share/warzone2100-master/sequences.wz "https://downloads.sourceforge.net/project/warzone2100/warzone2100/Videos/high-quality-en/sequences.wz?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fwarzone2100%2Ffiles%2Fwarzone2100%2FVideos%2Fhigh-quality-en%2Fsequences.wz%2Fdownload%3Fuse_mirror%3Dnchc%26r%3Dhttps%253A%252F%252Fsourceforge.net%252Fprojects%252Fwarzone2100%252Ffiles%252Fwarzone2100%252FVideos%252Fhigh-quality-en%252Fsequences.wz%252Fdownload&ts=1559653823"


***
***

(
if the above direct link does not work for some reason - 

download campaign videos manually here:

https://sourceforge.net/projects/warzone2100/files/warzone2100/Videos/high-quality-en/

and put them here:

~/.local/share/warzone2100-master/ 
)

***

The game can then be started using this command:

~/wz/install/bin/warzone2100