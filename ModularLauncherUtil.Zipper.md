Provides a wrapper for ICSharpCode.SharpZipLib  

# Methods  
## Unzip
	public static void Unzip(string Source File[, string Target Path])
Will unzip the Source File to the Target Path or, if not specified, to the folder the Source File is located in.  
### Usage  
	ModularLauncherUtil.Zipper.Unzip("C:\\somezipfile.zip", "C:\\users\\admin\\SomeFolder");

## Zip
	public static void Zip(string Source Folder, string Target File)
Zips the contents of the Source Folder into Target File.
### Usage
	ModularLauncherUtil.Zipper.Zip("C:\\users\\admin\\SomeFolder", "C:\\somezipfile.zip");