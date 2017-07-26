This is a fork of [[Oblomov/wiimote-pad|https://github.com/Oblomov/wiimote-pad]] aimed to support [[Atomic Bomberman|https://en.wikipedia.org/wiki/Atomic_Bomberman]] game running inside wine on Linux.

It is very easy to get it working:

1. Clone this repository
1. `git checkout atomic_bomberman`
1. `make`
1. Connect your Wiimotes via bluetooth
1. `sudo ./wiimote-pad` - sudo is needed to access `/dev/input/js*` devices
1. Start bomberman
1. **In bomberman, make sure to choose wiimotes with names ending with `(pad)` to control your players!**