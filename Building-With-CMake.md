### How to build with CMake ###
First we need a source distribution of Eagle. Get it from the releases page or from GIT as described in [[Getting Started]].

<ol>
<li>Unpack the archive into an empty directory using 7-zip (link at bottom of page).</li> 
<li>Go to your command line and cd to the directory where you unpacked Eagle. </li>
<li>Enter the following commands : </li>
<ol>
<li>mkdir build</li>
<li>cd build</li>
<li>cmake -G "CMAKE GENERATOR NAME" ..</li>
</ol>
<li>If all goes well, project files have been created and you are ready to build Eagle. </li>
<li>If not, you may need to tweak some of the following CMake variables in cmake-gui or at the command line using -DVAR=VALUE</li>
<ul>
<li>CMAKE_BUILD_TYPE=[Debug | Release]</li>
<li>CMAKE_INSTALL_PREFIX=PATH:/to/install/directory</li>
<li>A5DEPDIR=PATH:/to/allegro/deps</li>
<li>EAGLE_SHARED_LIBRARY_BUILD=[On|Off]</li>
<li>EAGLE_STATIC_LIBRARY_BUILD=[On|Off]</li>
<li>WANT_EXAMPLES=[On|Off]</li>
</ul>
</ol>

After building Eagle, we will move on to installing it. 

<h4>Installing Eagle</h4>
On Windows with MinGW-W64 : 
<pre>
mingw32-make
mingw32-make install
</pre>

On Linux with GCC : 
<pre>
make
sudo make install
sudo ldconfig
</pre>

<h5>Relevant links :</h5> 

https://www.7-zip.org 
 
http://www.cmake.org 
