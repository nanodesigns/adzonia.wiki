> THE GUIDE IS UNDER DEVELOPMENT

# AdZonia<sup>`v2.0.0`</sup>

> **Table of Contents**
> 1. [Installation](#1-installation)
> 2. [Add New Advertisement](#2-add-new-advertisement)<br>
> 2.1 [Adding Image Advertisement](#21-adding-image-advertisement)<br>
> 2.2 [Adding Code Advertisement](#22-adding-code-advertisement)<br>
> 3. [How to Display ad and Get Help](#3-how-to-display-ad-and-get-help)

## 1. Installation
* [<kbd>DOWNLOAD</kbd>](https://github.com/nanodesigns/adzonia/releases/) the latest version of AdZonia.
* Open the plugins folder under `/wp-content/plugins/` then _extract_ the `.zip` file there.
* Now browse the Plugins from admin panel, for example: `http://example.com/wp-admin/plugins.php` &mdash; you will find the plugin is listed there.
* Just Activate the plugin, and start using it.

## 2. Add New Advertisement
From Left panel, get to "AdZonia" - you will see the AdZonia list page. Now click on the <kbd>Add New AdZonia</kbd> to add new advertisment.
![adzonia-list-page](https://user-images.githubusercontent.com/4551598/30237716-a8e9004a-9559-11e7-9f38-1291f29ca032.jpg)

### 2.1 Adding Image Advertisement
The following image is self-explanatory:
![edit-adzonia-image-ad](https://user-images.githubusercontent.com/4551598/30237727-dc2d8408-9559-11e7-990a-05e6bc451f97.jpg)

* **Ad Type Image:** Choose the Ad Type "Image Ad".
* **Image:** Upload an image - it's _mandatory_.
* **Link URL:** If you want to link the image to somewhere, put the URL to the following field. It's optional.
* **End Date:** If you want to specify an End Date, mention the date on the following field. It's optional.
* **Location:** Choose any predefined place if you want. But don't forget, it's a beta feature. It's optional.
* **Publish:** When you are done, _Publish_ it.

### 2.2 Adding Code Advertisement
The following image is self-explanatory:
![edit-adzonia-code-ad](https://user-images.githubusercontent.com/4551598/30237734-f1068a96-9559-11e7-869b-4f61a72edd11.jpg)

* **Ad Type Code:** Choose the Ad Type "Code Ad".
* **Code:** Write down the code, or paste it into the textarea. Make sure it's safe for your site. You can place Google AdSense or any other Ad vendor's code into the area - it's _mandatory_.
* **End Date:** If you want to specify an End Date, mention the date on the following field. It's optional.
* **Location:** Choose any predefined place if you want. But don't forget, it's a beta feature. It's optional.
* **Publish:** When you are done, _Publish_ it.

## 3. How to Display ad and Get Help
New version of AdZonia added in-page Help tab. In AdZonia list, add and edit page, you will get the On-Screen help tab describing how to use AdZonia.
![help-tab](https://user-images.githubusercontent.com/4551598/30237758-5e92a96e-955a-11e7-9daf-37a8b9c746ef.png)

There are 4 alternative ways displaying AdZonia ads:

* **Shortcode** — The simplest is using a shortcode. The shortcode is that simple, just put `[adzonia id="#"]` into the body of any post or page or shortcode enabled widget. Just replace the _hash_ (`#`) with the ad ID.
* **Widget** — Using the AdZonia widget into any widget enabled area or sidebar. Just drag and drop the "AdZonia" widget into the sidebar, and choose the active (published) ad from the list.
* **PHP Code** — If you are a developer and want to use the PHP code into your template (theme) directly, just use this: `<?php if( function_exists('show_adzonia') ) show_adzonia(#); ?>`. Just replace the hash (`#`) with the ad ID.
* **Predefined Areas** — a new _beta feature_ is added to show advertisement in predefined areas, directly from the admin panel without any code. Just you have to set the location where you want to show the ad. (it’s an additional feature will work beside all the 3 mentioned above)

<strike>
## Adding New Advertisement
![adding new advertisement - WP AdZonia](https://github.com/nanodesigns/wp-adzonia/blob/master/assets/screenshot-2.png)
Add new advertisement from the "New AdZonia" sub menu under AdZonia menu. Follow the instructions below for appropriate fields:
* **Image ad:** For an image ad just upload the image using the image uploader. If the image uploader is not working, then upload the image using WordPress Media Uploader (Media > Add New) and copy & paste the image URL here in the AdZonia image field.<br>
To link the ad into anywhere just put a Target URL and the image ad would become click-able. (Don't forget to mention the `http://` before the URL)
* **Code Ad:** To add a Code Ad (that can be Adsense or any other Pay Per Click advertisement), just write down your own code and/or copy & paste the advertisement code.<br>
To specify an end date until when the advertisement would be displayed, just Choose a date and time in the End Date field using the Date-Time Picker. If the Date-Time Picker isn't working, just follow the format `YYYY/MM/DD 24:00` and write down your end date manually (i.e: `2038/11/28 23:59`).<br>
Optionally add a Title to the advertisement so that you can track the ad with its name, and can add an Excerpt to the ad so that you can have more details from the list view even without opening the ad in edit mode.
</strike>
<strike>
### Active/ Inactive Ad (Ad Status)
Any advertisement that is "Published" is an Active ad, and an advertisement can be Inactive by saving the ad as a "Draft".
</strike>
<strike>
### List of Advertisements
![List of Advertisements](https://github.com/nanodesigns/wp-adzonia/blob/master/assets/screenshot-1.png)
All the advertisements added to AdZonia are available under the "AdZonia" menu link in the admin panel. The following fields are there:
</strike>
<table>
<tbody>
<tr>
<th>Title</th>
<td>If you have given any title to the advertisement.</td>
</tr>
<tr>
<th>ID</th>
<td>An Unique ID for the advertisement, useful to showing the advertisement.</td>
</tr>
<tr>
<th>Preview</th>
<td>A preview will be available if it's an image ad.</td>
</tr>
<tr>
<th>Date</th>
<td>The date when the advertisement was published. The advertisement status will also be visible there.</td>
</tr>
<tr>
<th>Until</th>
<td>If you set the last date and time to the ad, then the date and time will be displayed here.</td>
</tr>
<tr>
<th>Shortcode</th>
<td>A ready-made shortcode for your ease to call the advertisement easily.</td>
</tr>
</tbody>
</table>

<strike>
If you want to see your custom saved "Excerpt" for the ad, just use the view-switcher on the right side of the screen.
</strike>