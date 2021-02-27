# Green paper
## Project: math-buddy
### External dependencies
---
* Project template reused from https://github.com/lefticus/cpp_starter_project
* Installed conan, ccache, cppcheck
* Other installations handled by conan
* imgui - Immediate mode GUI framework; render-engine agnostic
* sfml - Simple and Fast Multimedia Library. SFML provides a simple interface to the various components of your PC - System, window, graphics, audio and network.
* ccmake - The ccmake executable is the CMake curses interface. Project configuration settings may be specified interactively through this GUI.
* libfuzzer - a coverage-guided in-process fuzzing engine.
* AddressSanitizer - a dynamic memory error detector for C/C++.

### Lessons learned
---
* Conan
  - Conan has a conan-center where packages could be searched.
  - conanfile.txt list dependencies for the project, build system and import section.
* ccmake
  - Interactive cmake configuration using ncurses based GUI in Linux.
  ```shell  
     # opens interactive cmake UI
     ccmake -S . -B ./build
     # Once ccmake has finished setting up, press 'c' to configure the project, press 'g' to generate, and 'q' to quit.
     # Note - generate option will be available if configuration is success.
  ```
### Issues faced
---
* ccmake installation
  - cmake-ncurses-gui installation failing due to unmet dependencies when used with sudo apt-get install
  - Referred https://apt.kitware.com/ and updated.
  - cmake-ncurses-gui worked like a charm.

* Missing dependent packages while configuring
  - Install dependent packages using apt.


