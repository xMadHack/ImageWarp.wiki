xMadHack's
# [XMH] Tools

## Wiki links

- [Wiki Home](Home)
- [Documentation](Documentation)
- [Help and Support](Help)

![Img](https://i.imgur.com/2njVAbo.png?1)

## I. Tool Presentation

A set of tools for windows to work with images. Features summary:  
- Adds *thumbnails* generation to Windows Explorer for DDS [/b]files (including compressed formats).
- A simplistic image viewer: *LiteView*. Supports DDS formats.
- *TexPatcher*: A tool for blending textures in few clicks, integrated with the rest of the Image Suite, also supporting DDS format.
- Windows Explorer *context menu* entries for DDS and PNG files, with direct access to XMH tools. All grouped up in a single and convenient menu.

The premise is the following: When modding (as a modder producer or end user), it is frequent to access files from windows explorer. 
The workflow includes moving and copying files, opening with an image editor (sometimes only to convert them to another format), or with an image viewer (because Windows can't produce thumbnails for certain formats), etc. 
There is a great deal of repetitive task. xMadHack [XMH] mission is to produce tools to save you (us) time by automatizing and granting direct access to these frequent tasks. 
Once you install the tools, it will change and speed up your modding workflow.  

This first release (v1.0) Includes the listed tools. Note that they have not been tested massively, and a bugs are expected.  

Supports only Windows x64.  

Tested operative system: Windows 10 x64.

The tools support the opening of most DDS formats. However, the compressed DDS output format is always BC7 in the current version. (In future versions will be configurable).


## II. Features

### 1. DDS Thumbnails in Windows Explorer

Displaying thumbnail is neat feature when working with images. Sadly Windows does not provide support to generate them for DDS files.  
*This is how it looks with Windows 10 default thumbnails:*

![img](https://i.imgur.com/PjsFVNr.png)  

I tried Sagethumbs, but it produced horribly wrong thumbnails for compressed DDS files. So I made my own DDS thumbnail generation extension.  
*This is how it looks with XmhShellExtensions enabled:*

![img](https://i.imgur.com/vEj5uE2.png) 

### 2. LiteView: A simplistic Image Viewer

Can easily open DDS image formats, and also supports most Windows-friendly formats.

![img](https://i.imgur.com/BKB2oAj.png?1) 

### 3. Windows Explorer Context Menu for DDS and PNG files

Adds practical shortcuts to common operations, including format conversion of images. Supports conversion of multiple files at the same time.

![img](https://i.imgur.com/ONAbMG2.png?2)  

Converting them using the menu shortcut will create new files in the same folder (or overwrite if the target extension exists).

![img](https://i.imgur.com/K3bPZco.png?2)  

## III. Install instructions:

Extract the compressed file to the directory where you would like to place XMH Tools.

Go to your installation folder and execute 'XmhShellExtensionsInstaller.exe' and click on "Install". This will enable the integration with Windows.

![img](https://i.imgur.com/A6hChSX.png?1) 

### Done!

Dds thumbnails generation should be available, and the xMadhack context menu should appear when right-clicking DDS or PNG files.

It is up to you to generate shortcuts to the applications in that folder, if you wish to do so.   
If you wish to use LiteView as your official DDS (Or any Windows friendly format) image viewer, you need to associate it yourself using the "Open with" context menu of files, and manually selecting LiteView.exe in your installation path. 


## IV. Others

***"I understand the support for DDS, but besides that, why (only) PNG?"***

Two reasons: 
1. It is currently a widely supported image file. Compatibility is good.  
2. Lossless compression. That is a strong point. A low sized file that doesn't lose quality on save. 
What else do you need? There are for sure weakpoints, but they outweighted by the strong ones.

Other image formats might compete with PNG in each of those points, but overall, PNG wins.


### Remarks

Thumbnail generation for DDS files is nearly as fast as it happens with other images formats, except for large DDS files.  
Thumbnail generation for large DDS files (usually uncompressed, 4096x4096 or more (at least 70MB) might take some seconds to complete (from 1 sec to several). This depends mostly on your hard drive transfer speed, and partially on your GPU (in case of compressed dds files). 
As a measure of safety, if a thumbnail would take more than 30 secs, the generation will be aborted for that file.

Stay tunned. More tools are comming soon.

Have fun!


### Contribute!

The tools are offered for free and motivated by inspiration. Nonetheless, you are welcome to show your appreciation and support through any of the following means:

- With a pull request: [https://github.com/xMadHack/ImageWarp](https://github.com/xMadHack/ImageWarp)
- Be a Patreon: [https://www.patreon.com/xMadHack](https://www.patreon.com/xMadHack)  
- Donate to the effort: [https://paypal.me/xMadHack](https://paypal.me/xMadHack)

Any kind of help will move the project forward even further.

Kind regards,
xMadHack.