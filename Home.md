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

## Set header image
Go to _Customize > Header Image_; and select/upload an image. 

## Enable header call-to-action button
Go to _Customize > Header_. Ensure the "Display CTA button on header?" option is enabled. 

## Set social profiles
Go to _Customize > Social Profiles_. Header will display your active social profiles. Use the `[risbl-social]` shortcode to insert it in post or text widget. Before doing so, add this function with [the Code Snippets plugin](https://wordpress.org/plugins/code-snippets/). 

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
Create a new blank page; enable Text mode on the editor and paste [this HTML code](https://gist.githubusercontent.com/kharissulistiyo/d6f1b6e51b0a7f5f3f80815919532516/raw/20cccb2366356e5212d5b183f98c1aad93ccd8cf/quna-homepage.html). Switch back to visual mode and make your own image and content adjustments. To set it as your static front page, go to _Settings > Reading_ menu; choose a static page on homepage displays option and choose your newly created page for Homepage. Select a blog page when needed. 

## Display Instagram images
Go to _Customize > Social_ Feeds; and enter your Instagram username (without @). Before doing so, you're required to install and activate [the WP Instagram Widget](https://wordpress.org/plugins/wp-instagram-widget/).

## Change main color
Go to _Customize > Colors_. 

## Disable sidebar on single post 
The demo uses simple single post layout where sidebar disabled. To do so, go to _Customize > Post_; and check on the option that reads "Hide right sidebar on single post?". 

## Disable sidebar on homepage 
Go to _Customize > Page_; check on the option that reads "Hide right sidebar on home/blog archive page?". In this section you may also want to hide sidebar on default page template. Additionally you can disable comment on homepage and hide its page title as well. 

## Contact/support 
Send an email to _**kharisblank#gmail^com**_ if you have something I can help. 

_replace # with @_

_replace ^ with ._