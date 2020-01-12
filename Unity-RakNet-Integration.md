This is a Guide on how to Integrate RakNet into Unity.

# Win32

## 1. Generate the Swig wrapper files:
* Go to the Swig directory eg. "RAKNET_ROOTDIR/DependentExtensions/Swig"
* Run Swig 2.0.12 with the Following Command:
`"SWIG2.0.12_INSTALLDIRECTORY"/swig.exe -c++ -csharp -namespace RakNet -I”PATH_TO_RAKNETSOURCE” -I”SwigInterfaceFiles” -outdir SwigOutput\SwigCSharpOutput -o SwigOutput\CplusDLLIncludes\RakNet_wrap.cxx SwigInterfaceFiles\RakNet.i`

## 2. Create the wrapper DLL
* Create an empty project in VS
* Import RakNet source files with "Project->Add Existing Items"
* Import the generated RakNet_wrap.cxx with "Project->Add Existing Items"
### Setting Project "Configuration Properties":
1. General->Configuration Type = "Dynamic Library(.dll)"
2. General->Character Set = "Not Set"
3. C/C++->General->Additional Include Directories = "RAKNET_SOURCEDIR;%(AdditionalIncludeDirectories)"
4. C/C++->General->SDL checks = "No"
5. C/C++->Preprocessor->Preprocessor Definitions = "WIN32;_DEBUG;_RAKNET_DLL"
6. C/C++->Code Generation->Runtime Library = "Multi-threaded Debug DLL (/MDd)"
7. C/C++->Language->Conformance Mode = "No"
8. Linker->Input->Additional Dependencies = "ws2_32.lib;%(AdditionalDependencies)"
* Build the DLL

## 3. Import the created files into Unity
* Copy the DLL and C# files into a Unity projects "Plugins" folder
* If all went well you can now access the RakNet namespace in your C# scripts.

This Guide was inspired by a tutorial found [here](https://txcom2003.wordpress.com/2011/05/29/unity-3d-and-raknet-4/)

# Android
## 1. Generate the Swig wrapper files:
* Go to the Swig directory eg. "RAKNET_ROOTDIR/DependentExtensions/Swig"
* Run Swig 2.0.12 with the Following Command:
`"SWIG2.0.12_INSTALLDIRECTORY"/swig.exe -c++ -csharp -namespace RakNet -I”PATH_TO_RAKNETSOURCE” -I”SwigInterfaceFiles” -outdir SwigOutput\SwigCSharpOutput -o SwigOutput\CplusDLLIncludes\RakNet_wrap.cxx SwigInterfaceFiles\RakNet.i`

## 2. Create the wrapper lib.
* Create a directory structure somewhere as follows:
<pre>
.
+-- jni
|  +-- src
|  +--Android.mk
|  +--Application.mk
+-- libs
</pre>
* Copy or Link the RakNet source files and the generated swig wrapper files into the `src` directory.
* Open the `Android.mk` make file and enter following code:
```
LOCAL_CPP_FEATURES += exceptions
LOCAL_CPPFLAGS  := -std=c++11
LOCAL_CPPFLAGS += -fexceptions
LOCAL_CPPFLAGS += -frtti
LOCAL_PATH := $(call my-dir) 
include $(CLEAR_VARS) 
LOCAL_MODULE := RakNet 
MY_PREFIX := $(LOCAL_PATH)/src/
MY_SOURCES := $(wildcard $(MY_PREFIX)*.cpp) 
LOCAL_SRC_FILES += $(MY_SOURCES:$(MY_PREFIX)%=src/%)
include $(BUILD_SHARED_LIBRARY)
LOCAL_C_INCLUDES := /include
```
* Open the `Application.mk` make file and enter following code:
```
APP_STL := c++_static
APP_CPPFLAGS += -fexceptions -frtti
```
* Install the latest AndroidNDK and run ndk-build in the root directory (Use Linux, WSL or Cygwin).
* If all went well you can find the library files for the corresponding architectures inside the libs folder.