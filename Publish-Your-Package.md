Creator Central can import a package locally.  You can use this feature to test your package/widget before publishing it.

A standard package for Creator Central is a zipped file with extension `creatorCentral`. It usually looks like this. 
![creator central package file format](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/creator_central_package.png)

There is a folder that contains a [PackageConfig.json](Package-Configuration), a runtime application (JavaScript or native binaries), a [Property View](Architecture#property-view) html file (if needed), and some resources files. Check [here](Architecture#package) to find more detail information.

You can downalod a [sample package](https://github.com/AVerMedia-Technologies-Inc/IFTTT/blob/main/Release/com.avermedia.ifttt.creatorCentral) file from our [IFTTT Webhooks](https://github.com/AVerMedia-Technologies-Inc/IFTTT) project and unzip it with any file archive utility.

We also have a simulator software with every SDK release to help you develop your package and widget more easily. Check our [Releases](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/releases) section and download it. It can directly test your package and widgets before publish it.