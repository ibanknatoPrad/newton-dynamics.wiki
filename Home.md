[Welcome to the newton-dynamics wiki!](https://github.com/ibanknatoPrad/newton-dynamics/wiki/Home/)


newton-dynamics


https://github.com/ibanknatoPrad/newton-dynamics/releases/tag/1.53

<img width="250" height="70" alt="image" src="https://github.com/user-attachments/assets/8ed1309a-1576-4aaf-9965-37f5853787dd" />

[swig.exe link](https://github.com/ibanknatoPrad/newton-dynamics/blob/master/applications/blenderPlugin/pyScene/project_vs2008/swigwin-2.0.0/swig.exe) 

[<img width="144" height="45" alt="image" src="https://github.com/user-attachments/assets/72520b88-c0bc-4539-a9bc-e4abff6b8b17" />
](https://www.swig.org/download.html)

[<img width="588" height="487" alt="image" src="https://github.com/user-attachments/assets/9120d0c4-9219-42fa-aaa2-bcc344437f0f" />
](https://web.archive.org/web/20070624162721/http://www.newtondynamics.com/downloads.html)

Newton dynamics is a realistic, cross-platform physics simulation library. It can easily be integrated into games and game engines and provides top of its class performance and simulation stability.
Ongoing development and a permissive license makes Newton Dynamics a top choice for all kinds of projects from scientific projects to game engines.

* Links to **demos**, **tutorial**, **FAQ**, etc: <https://github.com/MADEAPPS/newton-dynamics/wiki>
* Main project page: <http://newtondynamics.com>
* Forums and public discussion: <http://newtondynamics.com/forum/index.php>

Compiling Newton
================

## Windows and OSX
Project files for Visual Studio and XCode are provided, mainly

* Newton Core and packages: [sdk/projects/](sdk/projects/)
* demo sandbox: [applications/demosSandbox/projects/](applications/demosSandbox/projects/)

## Linux
There are Unix makefiles in the project folders mentioned above, but it is *highly* recommended to use CMake instead.

Newton Core does not have any third party dependencies.

To build the demo sandbox the following packages need to be installed:
* OpenGL
* glfw3
* OpenAL
* TinyXML

All of these should be available on any major Linux distribution (with associated `-dev` or `-devel` packages).

Alternatively they can be found in the folder [sdk/thirdParty/](sdk/thirdParty/) and built from source.


License
=======
Newton Dynamics is licensed under the zlib open source license, with little if any practical difference between them.

See `LICENSE` for the full content of the licenses.

Authors
=======
Newton Dynamics is a project of Julio Jerez and Alain Suero. See `AUTHORS` for a full list of contributors.
