
### What is a plugin? 
The TRCWeb application is extensible via "plugins". A plugin runs 100% client side as single-page HTML + JScript app within the TRC Web application. TRC Web provides login credentials and the plugin itself makes direct REST calls to the TRC service. 

### Anatomy of a Plugin 

1. PluginManifest.json - the manifest file describing the plugin. This is used to register the plugin.  
2. Index.html - this is the main entry point.  This renders the basic html frame for the plugin and 
3. Logo.png - a logo for the plugin. 
4. PluginMain() - a JScript entry point function. The host will automatically call this and pass it login credentials that the plugin can use to call the service. 

A plugin is a single-page-app and so it also includes JScript files (starting with PluginMain). A minimalist plugin could have the jscript as 'script' tags directly in Index.html, but that is not recommended. 
There are JScript wrappers to call TRC at https://github.com/Voter-Science/TrcLibNpm. 
These are exposed as a commonJS module and the sample template consumes them via Browserify. 

