![Quna WordPress Theme](https://demo.kharis.risbl.co/wp-content/uploads/2018/12/screenshot.png)

# Quna Documentation

**Main features:**
- Custom logo
- Custom header image
- Social profiles
- Instagram feed
- 1 sidebar widget area
- 5 footer widget areas
- Custom Google Fonts
- Color customization

## First thing first 
Once Quna is activated, go to **_Appearance > Install Plugins_** to install and activate all required plugins. 

## One click demo import 
You can import the pre-defined homepages and other supporting pages by going to **_Appearance > Import Demo Data_**. This option is only available if the **One Click Demo Import** plugin is enabled. 

The import panel looks like this: 

![Quna one click demo data import](https://themes.weeizz.com/wp-content/uploads/2019/01/quna-one-click-demo-data-options.png)

[Enable imported page as site's front page](https://github.com/kharissulistiyo/quna/wiki#replicate-home-page-layout)

## Set header image
Go to _**Customize > Header Image**_; and select/upload an image. 

For landing page with Frontpage template enabled, you can choose the header image from **_Custom Header_** option. This option appears in the page editing panel after **Unique Headers** plugin enabled. 

![Page custom header](https://themes.weeizz.com/wp-content/uploads/2019/01/quna-custom-header.png)

It overrides the image uploaded in **_Customize > Header Image_**. 

Please not that importing the demo data might not automatically set page's custom header. Thus you'd need to upload it yourself. 

## Enable header call-to-action button
Go to _**Customize > Header**_. Ensure the "Display CTA button on header?" option is enabled. 

## Enable sticky menu 
Main menu can be set to be sticking or floating on top of the screen upon screen scrolls. This option is in _**Appearance > Customize > Quna Options > Header**_. It presents only if [Quna Design Pack plugin](https://themes.weeizz.com/quna-design-pack/) is activated; and not working on Quna version older than 1.0.6. If you're running version 1.0.6 or later, the Quna Design Pack plugin can be installed through _**Appearance > Install Plugins**_ menu. 

Visit [this link](https://themes.weeizz.com/quna-design-pack/) to know more about extra features of this plugin. 

## Set social profiles
Go to _**Customize > Social Profiles**_. Header will display your active social profiles. Use the `[risbl-social]` shortcode to insert it in post or text widget. Before doing so, add this function with [the Code Snippets plugin](https://wordpress.org/plugins/code-snippets/). 

```
/**
 * Shortcode init
 */
add_action('init', 'quna_shortcode_init');
function quna_shortcode_init() {
   add_shortcode('risbl-social', 'quna_social_profiles_icons');
}
```

## Replicate home page layout
You can use the _**Import Demo Data**_ menu under _**Dashboard > Appearance**_.

The imported page is actually a normal page and won't appear in your site's front page until you select it to act like so. To set it as your static front page, go to _**Settings > Reading**_ menu; choose a static page on homepage displays option and choose your newly created page for Homepage. Select a blog page when needed. 

## Display Instagram images
Go to _Customize > Social_ Feeds; and enter your Instagram username (without @). Before doing so, you're required to install and activate [the WP Instagram Widget](https://wordpress.org/plugins/wp-instagram-widget/).

## Change main color
Go to _**Customize > Colors**_. 

More richer colors personalization comes since version 1.0.5. It's availabe under _**Appearance > Customize > Quna Options > Colors**_. It requires [Kirki plugin](https://wordpress.org/plugins/kirki/) enabled. 

![Quna colors options](https://themes.weeizz.com/wp-content/uploads/2019/01/quna-customize-colors-2.gif)

## Disable sidebar on single post 
The demo uses simple single post layout where sidebar disabled. To do so, go to _**Customize > Post**_; and check on the option that reads "Hide right sidebar on single post?". 

## Disable sidebar on homepage 
Go to _**Customize > Page**_; check on the option that reads "Hide right sidebar on home/blog archive page?". In this section you may also want to hide sidebar on default page template. Additionally you can disable comment on homepage and hide its page title as well. 

## Canvas page template
This option allows you to use page's content to show without site header, sidebar and footer. Like a blank canvas, page's title will be in invisible as well. 

![Quna Canvas page example screenshot](https://themes.weeizz.com/wp-content/uploads/2019/09/quna-canvas-page-template-example.png)

To enable it, in _**Page Attributes**_ box, choose _**Quna Canvas**_ template.

![Page Attributes box](https://themes.weeizz.com/wp-content/uploads/2019/09/page-attributes.png)

See these examples: 
* [Canvas page 1](https://themes.weeizz.com/quna/quna-canvas-page-1/)
* [Canvas page 2](https://themes.weeizz.com/quna/quna-canvas-page-2/)

## Contact/support 
Send an email to _**kharisblank#gmail^com**_ if you have something I can help. 

_replace # with @_

_replace ^ with ._

## Changelogs 
Open the theme's _readme.txt_ file or visit [this link](https://git.io/fhWoO). 