### How to build with CMake ###
First we need a source distribution of Eagle. Get it from the releases page or from GIT as described in [[Getting Started]].

1. Unpack the archive into an empty directory using 7z (http://www.7-zip.org). 
2. Go to your command line and cd to the directory where you unpacked Eagle. 
3. Enter the following commands : 
<ol>
<li>mkdir build</li>
<li>cd build</li>
<li>cmake -G "CMAKE GENERATOR NAME" ..</li>
</ol>
4. If all goes well, project files have been created and you are ready to build Eagle.