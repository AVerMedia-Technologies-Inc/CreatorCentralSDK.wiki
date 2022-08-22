# Requirement

A proper package will include:
- [PackageConfig.json](Package-Configuration)
- Runtime, javascript or binary executable files.
- Resource files, icons.
- [Property View](Property-View) (Optional)

Check [Architecture](Architecture#package) to find more detail information.

# Deploy

Creator Central can import a package locally.  You can use this feature to test your package/widget before publishing it.

## Use Export Tool

We also have a simulator software with every SDK release to help you develop your package and widget more easily. It can directly test your package and widgets before publish it. It can export the package file and deploy to our widget store.

Check our [Releases](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/releases) section and download it. 

## Manually made

A standard package for Creator Central is a zipped file with extension `creatorCentral`. It usually looks like this. 
![creator central package file format](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/creator_central_package.png)

You can zip your package into a single file and rename the extension to `creatorCentrl`. 

You can downalod a [sample package](https://github.com/AVerMedia-Technologies-Inc/IFTTT/blob/main/Release/com.avermedia.ifttt.creatorCentral) file from our [IFTTT Webhooks](https://github.com/AVerMedia-Technologies-Inc/IFTTT) project and unzip it with any file archive utility.