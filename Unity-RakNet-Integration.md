This is a Guide on how to Integrate RakNet into Unity on Windows.

## 1. Generate The Swig Wrapper Files:
* Go to the Swig Directory Eg. "RAKNET_ROOTDIR/DependentExtensions/Swig"
* Run Swig 2.0.12 with the Following Command:
`"SWIG2.0.12_INSTALLDIRECTORY"/swig.exe -c++ -csharp -namespace RakNet -I”PATH_TO_RAKNETSOURCE” -I”SwigInterfaceFiles” -outdir SwigOutput\SwigCSharpOutput -o SwigOutput\CplusDLLIncludes\RakNet_wrap.cxx SwigInterfaceFiles\RakNet.i`

## 2. Create the Wrapper DLL
* Create an Empty CLR Project in VS
* Import RakNet Source Files with "Project->Add Existing Items"
* Import the generated RakNet_wrap.cxx with "Project->Add Existing Items"
### Setting Project "Configuration Properties":
1. General->Configuration Type = "Dynamic Library(.dll)"
2. General->Character Set = "Not Set"
3. C/C++->General->Additional Include Directories = "RAKNET_SOURCEDIR"
4. C/C++->Preprocessor->Preprocessor Definitions = "WIN32;_DEBUG;_RAKNET_DLL"
5. C/C++->Code Generation->Runtime Library = "Multi-threaded Debug DLL (/MDd)"
6. Linker->Input->Additional Dependencies = "ws2_32.lib $(NOINHERIT)"
* Build the DLL

## 3. Import the Created Files into Unity
* Copy the DLL and C# Files Into a Unity Projects "Plugins" folder
* If all went well you can now Access the RakNet Namespace via "using RakNet;" in your C# Scripts.

This Guide was Inspired by a Tutorial found [here](https://txcom2003.wordpress.com/2011/05/29/unity-3d-and-raknet-4/)