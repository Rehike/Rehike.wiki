# Configuration

Rehike has a `config.json` file located in the root directory of it, next to `index.php` and such. This document will detail what each configuration key in it does.

## What the `config.json` file looks like

<pre>
{
    "useRingoBranding": true,
    "uploadMenuType": "MENU",
    "useGridHomeStyle": false,
    "versionInFooter": true,
    "useReturnYouTubeDislike": true,
    "enableRehikeDebugger": false,
    "largeSearchThumbs": true,
    "byTextOnByline": false,
    "noViewsText": false,
    "movingThumbnails": true,
    "guideOnWatchPage": false,
    "hhCSSFixes": true,
    "accountPickerYtStudio": true
}
</pre>

|Contents                                                 |
|---------------------------------------------------------|
| 1. [`useRingoBranding`](#useringobranding)              |
| 2. [`uploadMenuType`](#uploadmenutype)                  |
| 3. [`useGridHomeStyle`](#usegridhomestyle)      |
| 4. [`versionInFooter`](#versioninfooter)                |
| 5. [`useReturnYouTubeDislike`](#usereturnyoutubedislike)|
| 6. [`enableRehikeDebugger`](#enablerehikedebugger)      |
| 7. [`largeSearchThumbs`](#largesearchthumbs)            |
| 8. [`byTextOnByline`](#bytextonbyline)                  |
| 9. [`noViewsText`](#noviewstext)                       |
| 10. [`movingThumbnails`](#movingthumbnails)             |
| 11. [`guideOnWatchPage`](#guideonwatchpages)            |
| 12. [`HHCSSFixes`](#hhcssfixes)                         |
| 13. [`accountPickerYtStudio`](#accountpickerytstudio)   |


## `useRingoBranding`

Enables/disables the use of the current logo, and a bright red color.

`true`:

![The top left of the YouTube homepage, with the current logo and bright red.](https://user-images.githubusercontent.com/99076687/196431923-821ba5a5-304b-4332-9e01-9b527d9cbf67.png)

`false`:

![The top left of the YouTube homepage, with the old logo from 2015/2016, and a darker red color.](https://user-images.githubusercontent.com/99076687/196431917-56c406ed-854b-466e-bbbe-e40344527bcc.png)

## `uploadMenuType`

Sets the display of the "Upload" menu/button found in the top right of the page.

`"BUTTON"`:

![The top right of the YouTube masthead, with a default-styled button that reads "Upload".](https://user-images.githubusercontent.com/99076687/196431873-965634c1-3d9c-4d9c-9d42-c21c79294a84.png)

`"ICON"`:

![The top right of the YouTube masthead, with an icon-button, depicting an arrow facing up, with a horizontal line below it.](https://user-images.githubusercontent.com/99076687/196431881-95c21018-8537-4e20-b863-18e45e8aa1bb.png)

`"MENU"`:

*(Note: You can use any value that is not "BUTTON" or "ICON" for this, as it is the default and the fallback.)*

![The top right of the YouTube masthead, with a icon-button, depicting a camera with a plus icon inside it. Below it is a menu with the options "Upload video" and "Go live".](https://user-images.githubusercontent.com/99076687/196431888-3cc299d3-dba7-4bf8-b294-b75afc6d5cb2.png)

## `useGridHomeStyle`:

Toggles the grid-style homepage, like Polymer. This homepage has no shelves. Instead it is all one section. However, you gain the ability to view the videos in a list view.

`true`:

|Grid|List|
|----|----|
|![The shelfless WEB V2 homepage in a grid format](https://user-images.githubusercontent.com/99076687/196431949-dcd6698c-cdb0-4521-9623-e78775e0df02.png)|![The shelfless WEB V2 homepage in a list format](https://user-images.githubusercontent.com/99076687/196431970-27046151-a19e-4d8e-9ae8-d585f7506997.png)|

`false`:

![The shelved ANDROID homepage in Hitchhiker's format.](https://user-images.githubusercontent.com/99076687/196431931-4942dbbd-29b5-45cd-a35b-65cee4aedc88.png)

## `versionInFooter`

Shows the Rehike version in the footer, which links to the version page.

`true`:

![The footer with the Rehike version in the primary links.](https://user-images.githubusercontent.com/99076687/196432004-581911a3-7b88-4454-a51e-8f669f1af7f3.png)

`false`:

![The footer without the Rehike version in the primary links.](https://user-images.githubusercontent.com/99076687/196431985-3ef477a7-0795-4635-8d0b-734e41241cc3.png)

## `useReturnYouTubeDislike`

Enables/disables showing dislikes and sparkbar on watch page, using data from the [Return YouTube Dislike](https://returnyoutubedislike.com/) API.

`true`:

![The bottom right of the main watch panel, with dislikes and the sparkbar.](https://user-images.githubusercontent.com/99076687/196431908-8c6335a0-d6fb-4199-82a2-cfbb28fc0c3b.png)

`false`:

![The bottom right of the main watch panel, without dislikes and the sparkbar.](https://user-images.githubusercontent.com/99076687/196431898-a2508b9b-fb29-4e58-94bf-eb1f720ae8d6.png)

## `enableRehikeDebugger`

Enables the Rehike debugger. Also useful if errors somehow get spat out into the document and fuck up your entire experience.

## `largeSearchThumbs`

Enables/disables large thumbnails on search.

`true`:

![A video on search, with a large thumbnail and title text.](https://user-images.githubusercontent.com/99076687/196431818-1c03cb85-ae83-4a4c-b57e-fcac3329bc24.png)

`false`:

![A video on search, with the regular tile video size.](https://user-images.githubusercontent.com/99076687/196431809-7766cf45-e2f7-490d-a5f3-15182e835a3a.png)

## `byTextOnByline`

Enables/disables the showing of "by" before the author's name on videos.

`true`:

![A video, with the byline reading "by Rick Astley".](https://user-images.githubusercontent.com/99076687/196431768-21684868-9626-4c52-8b1e-d463cf699ce9.png)

`false`:

![A video, with the byline reading "Rick Astley".](https://user-images.githubusercontent.com/99076687/196431758-2a4f8492-e37b-4d24-8d62-235f18fb17a7.png)

## `noViewsText`

Enables/disables the hiding of the "views" text after the view count on the watch page.

`true`:

![The bottom right of the main watch panel, with the view count reading "1,248,508,383".](https://user-images.githubusercontent.com/99076687/196431868-e577f8f1-e2fe-4005-8ae1-3e420e80e693.png)

`false`:

![The bottom right of the main watch panel, with the view count reading "1,248,508,383 views".](https://user-images.githubusercontent.com/99076687/196431862-4119aa96-191d-4f1c-9e61-32cd2881b833.png)

## `movingThumbnails`

Enables/disables animated previews upon hovering over a video.

`true`:

![A homepage video being hovered over, showing an animated preview of the video.](https://user-images.githubusercontent.com/99076687/196431848-af6a974c-5afe-46d2-a899-f86b82efe848.png)

`false`:

![A homepage video being hovered over, with no preview, and instead continuing to show the thumbnail.](https://user-images.githubusercontent.com/99076687/196431835-25171889-9937-4156-99f5-f6d68f8fa34f.png)

## `guideOnWatchPage`

Enables/disables guide pinning on the watch page.

`true`:

![Watch page, with the guide pinned to the left side of the screen, like many other pages.](https://user-images.githubusercontent.com/99076687/196431791-e0ad2a77-6f03-42a3-948d-fb97d8d1b68b.png)

`false`:

![Watch page without any guide, like normal.](https://user-images.githubusercontent.com/99076687/196431776-de02b160-bfc7-4fe9-99b5-eb80a5096c6d.png)

## `hhCSSFixes`

Consistency/bug fixes for default Hitchhiker CSS. This may conflict with CSS themes, so set it to `false` if you encounter any issues with themes.

## `accountPickerYtStudio`

Dictates whether the button in the account picker links to Creator Studio or YouTube Studio.

`true`:

![Account picker with "YouTube Studio" button.](https://user-images.githubusercontent.com/99076687/196431752-5e5f95c0-2e3b-4f41-b816-adff00a84bf7.png)

`false`:

![Account picker with "Creator Studio" button.](https://user-images.githubusercontent.com/99076687/196431742-86b15f3d-7b96-49ec-8033-adc29e8d8fb3.png)