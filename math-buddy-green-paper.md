# Green paper
## Project: math-buddy
---
* Project template reused from https://github.com/lefticus/cpp_starter_project
* Installed conan, ccache, cppcheck
* Other installation handled by conan
* imgui - Immediate mode GUI framework; render-engine agnostic
* sfml - Simple and Fast Multimedia Library. SFML provides a simple interface to the various components of your PC - System, window, graphics, audio and network.
* Installed ccmake - The ccmake executable is the CMake curses interface. Project configuration settings may be specified interactively through this GUI.
---
Issues faced
* ccmake installation
  - cmake-ncurses-gui installation failing due to unmet dependencies when used with sudo apt-get install
  - Referred https://apt.kitware.com/ and updated.
  - cmake-ncurses-gui worked like a charm.


