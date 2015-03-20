## Getting Started
### Pre-Requisites for Building the SDK
* Visual Studio 2013 (Community, Pro or Ultimate editions)
* Visual Studio SDK  
To build the VSIX packages for integration with Visual Studio, you must have the Visual Studio SDK matching the version of VS you intend to target (e.g. VS2012, VS2013 or VS2015). The build system will automatically skip generation of the VSIX package for a given version of VS if the corresponding VSSDK is not found.

### Setting up your local repository
1. Fork the repository from GitHub  
This will create public copy of the repository in your GitHub account on the GitHub servers. All pull requests must come from a public GitHub repository.
2. Clone your forked repository to your local system
When deciding on the location on your local system it is recommended to use a path that will leave at least one level of directory hierarchy from the root to accommodate the additional binaries from step #3 (See the example following these steps for more details, the cloned folder is named `netmf-interpreter` in the example. )  
3. Download the [binary tools](http://netmf.github.io/downloads/build-tools.zip) zip file  
The zip contains binaries necessary to build the SDK along with support files needed to build custom device images. Our longer term goal is to remove the need for these binaries - so they are a separate download at present.
4. Unzip the contents of the tools zip to the parent folder of the repository, that is the tools and bin folders in the zip should become siblings of the folder containing the repository.

For example:  
```  
...\GitHub\NETMF\
|
+---------------\Bin
|
+---------------\netmf-interpreter  
|
+---------------\Tools  
```  

### Building the Code
**NOTE:** There are a number of online tutorials for how to build the NETMF code that list additional steps that are not applicable to the v4.4 and later. You should treat these as highly advanced optimization hints and reviewed with a skeptical eye as the issues the original authors faced and wrote the article to deal with, may not exist anymore. Some contained steps that were simply unnecessary. However, in some cases the instructions are just wrong or potentially problematic due to a confusion on the differences between the Porting Kit and raw source tree builds that previously existed. Hopefully with the move to GitHub, a regularly updated WIKI and the simpler build support in V4.4 we can eliminate the confusion.

#### Building the SDK
1. Open a command prompt and navigate to the root of the repository
2. Run the build_sdk.cmd command script to generate a new SDK MSI and VSIX packages.  
This will generate the SDK installer MSI and the VSIX packages in the BuildOutput folder:  
`...\netmf-interpreter\BuildOutput\public\Release\Server\msm\MicroFrameworkSDK.MSI`  
`...\netmf-interpreter\BuildOutput\public\Release\Server\dll\netmfvs2012.vsix`  
`...\netmf-interpreter\BuildOutput\public\Release\Server\dll\netmfvs2013.vsix`  

#### Building a firmware solution
1. Open a command prompt and navigate to the root of the repository
2. Run `setenv_<toolset> <args>` to set up the build environment for the tool-set you have.  
Example: `C:\GitHub\Netmf\netmf-interpreter>setenv_mdk 5.05`  
**NOTE:** For the ARMCC tool chain the version number provided to setenv_mdk.cmd is the **compiler version number** and **NOT** the KEIL MDK/uVision version number. (e.g. for KEIL MDK v5.14 the ARMCC version is 5.05) This is to keep the settings consistent between the KEIL and ARM DS-x tool suites, which share the same compiler.
3. Navigate to the `Solutions\<platformname>` folder for the platform you wish to build
4. Run msbuild to build the firmware  
While a simple `msbuild` with no arguments is enough it tends to make for a noisy display. An easier to follow and faster build is achieved by providing the options for generating a detailed log file but use only minimal logging to the console window as follows:  
`msbuild /flp:verbosity=detailed /clp:verbosity=minimal`  
This will build the Release version of the firmware for FLASH. If you want to build the debug version simply add 
`/p:FLAVOR=Debug` to the command line to set the FLAVOR property to Debug.

A commonly used shortcut for the build command is to use a command line alias via DOSKEY as follows:  
`DOSKEY mfbld=cls$Tmsbuild /flp:verbosity=detailed /clp:verbosity=minimal $*`

This sets up an alias command `mfbld` that clears the screen and runs msbuild with the previously mentioned logging settings. Furthermore, any additional arguments specified on the command line when using the mfbld alias are passed directly on to msbuild.


