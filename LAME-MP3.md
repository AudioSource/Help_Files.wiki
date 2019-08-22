To enable MP3 streaming on Windows, you must follow these instructions:

Download LAME libmp3lame binaries from http://www.rarewares.org/mp3-lame-libraries.php. The download page includes 32-bit and 64-bit versions. Make sure the version you download matches the version of Mixxx that you use, not the version of Windows. If you are on 64bit Windows but are using 32bit Mixxx, you need the 32bit (“x86”) version of the library. 
Unpack the downloaded ZIP archive. You may need to install a utility for extracting archives like the free 7zip. 
Copy libmp3lame.dll to the location you have installed Mixxx, probably C:\Program Files\Mixxx\ 
If you are running Mixxx 1.11 or earlier, you must also rename libmp3lame.dll to lame_enc.dll.