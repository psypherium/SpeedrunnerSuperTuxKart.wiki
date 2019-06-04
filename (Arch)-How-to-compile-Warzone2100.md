# from a clean install, you can run the following commands to build Warzone2100 from source:



sudo pacman -S base-devel

sudo pacman -S --noconfirm qt5-script sdl2 libtheora openal libvorbis glew physfs xorg-xrandr fribidi ttf-dejavu gdb asciidoc wkhtmltopdf gettext autoconf automake gcc ninja

git clone --depth 1 https://github.com/Warzone2100/warzone2100

cd warzone2100

git submodule update --init --recursive

cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX:PATH=~/wz/install -GNinja

cmake --build build --target install