
### What is a plugin? 
The TRCWeb application is extensible via "plugins". A plugin runs 100% client side as single-page HTML + JScript app within the TRC Web application. TRC Web provides login credentials and the plugin itself makes direct REST calls to the TRC service. 

### Anatomy of a Plugin 

1. [[PluginManifest.json|PluginManifest.Json]] - the manifest file describing the plugin. This is used to register the plugin.  
2. Index.html - this is the main entry point.  This renders the basic html frame for the plugin. See https://github.com/Voter-Science/TrcPluginTemplate/blob/master/public/index.html for an example. 
3. Logo.png - a logo for the plugin. This is sized to 48x48 pixels. 
4. PluginMain() - a top-level JScript entry point function. This must be callable from the Index.html page and not in a module. The host will automatically call this and pass it login credentials that the plugin can use to call the service. 

A plugin is a single-page-app and so it also includes JScript files (starting with PluginMain). A minimalist plugin could have the jscript as \<script\> tags directly in Index.html, but that is not recommended. 

Aside from the initial PluginMain() function, Plugins are unopinionated about build process, transpilers (TypeScript vs. JScript), module systems (none, CommonJs, etc), etc.  
There are JScript wrappers to call TRC at https://github.com/Voter-Science/TrcLibNpm. 
These are exposed as a commonJS module and the sample template consumes them via Browserify. 

### Plugin Gallery 
TrcWeb hosts a curated gallery of plugins. 
Contact Info@Voter-Science.com to submit a plugin to the gallery. 

### Cooperating between plugins

You can provide a direct link to a plugin by appending '&plugin=MyPlugin' to the TRC login link. 
   `https://canvas.voter-science.com/home/sheet?code=xxxx&plugin=MyPlugin`


Plugins can also link to each other. PluginMain() is passed an options parameter with a URL that can be constructed to :
* a) specify a plugin Id (from that plugin's manifest) to jump to that specific plugin. or b) specify a set of tags to select from a list of plugins matching those tags. 
* pass it a specific RecId to indicate that the plugin "show" that RecId. The specific behavior there depends on the plugin.  A plugin should have the "_single" tag if supports this behavior. 

For example, the [Search Plugin](https://github.com/Voter-Science/TrcPlugin.Search) lets you search for a specific record, and then jump to another plugin (Map, History, etc) to view that individual in more detail.

