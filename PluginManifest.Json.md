A plugin requires a manifest file named PluginManifest.Json. This is conceptually similar to how Node requires Package.Json. 


A sample manifest is at: https://github.com/Voter-Science/TrcPluginTemplate/blob/master/public/PluginManifest.json 

```
{
    // ID must be unique on the gallery
    "Id": "PluginTemplate",

    // A brief friendly name of the plugin 
    "Name": "An empty plugin",

    // Description information about the plugin. 
    "Author" :  "Voter-Science",
    "Website" :  "https://github.com/Voter-Science/TRC-API-Samples",
    "Description": "An empty plugin that just gets the initial login and shows basic sheet properties.",        

    // Semantic version of the plugin. 
    "Version": "1.0.0", 

    // tags for this plugin. 
    "Tags": [ "demo"  ]
}
```