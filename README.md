![Header Search Popup for Joomla with the search panel open below a menu icon](docs/images/header-search-popup.svg)

<p align="center">
  <strong><a href="https://github.com/JoomTheme-Extensions/HeaderSearchPopup/releases/download/v2.0.0/mod_headersearchpopup-2.0.0.zip">Download v2.0.0 ZIP</a></strong> &nbsp; · &nbsp;
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="#upgrading-from-pro">Upgrade from Pro</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/HeaderSearchPopup/releases/tag/v2.0.0">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/HeaderSearchPopup/issues">Support</a>
</p>

# Header Search Popup

Give visitors a search box without giving up space in your Joomla header. A click on a menu link or button opens a compact popup or a fullscreen search panel. Joomla Smart Search handles the results.

**Free and open source** · Joomla 6.2.2+ in the 6.x series · PHP 8.3+ · English and Turkish

## Installation

1. Download the **[installable module ZIP](https://github.com/JoomTheme-Extensions/HeaderSearchPopup/releases/download/v2.0.0/mod_headersearchpopup-2.0.0.zip)** from the release assets. GitHub’s automatic source archives contain the repository files.
2. In Joomla Administrator, go to **System → Install → Extensions** and upload the ZIP.
3. Open **Content → Site Modules → Header Search Popup**. Hide the title, publish the module and assign it to the pages where visitors should see search.
4. Choose one of the setups below. Save the module and test a search for a word in a published article.

### Use a built-in button

Choose a visible header position such as `search` in Cassiopeia. Enable **Show built-in search button**, then choose **Icon only**, **Text only** or **Icon + text**. The magnifier uses inline SVG. The submit label also provides the accessible name for an icon-only button.

### Use a menu link

1. Turn off **Show built-in search button**. Publish the module in a position your template renders. Cassiopeia’s `debug` position works with Joomla debugging disabled.
2. Give your search menu item the **Link Class** `js-search-toggle` without the dot. A link to your Smart Search results page also works when JavaScript is unavailable.
3. In the module, set **Trigger selector** to `.js-search-toggle`. Clear **Trigger URL** to use only the selector.

If you cannot edit the link class, set **Trigger URL** to the local menu path, for example `/search`. Use distinct selectors and paths for multiple instances.

## Customize the search experience

| Setting | What it controls |
| --- | --- |
| Popup | Width, alignment and spacing around the trigger. On mobile, the field and submit button stack and the arrow disappears. |
| Fullscreen | A centered form with a close button in the top corner. |
| Motion | Fade, slide or zoom with adjustable duration. Reduced motion preferences are respected. |
| Appearance | Background colors, corner radius, shadow and template CSS classes for form controls. |
| Language | Leave the placeholder and submit label empty to use the site language. |
| Search destination | The default is `index.php?option=com_finder&view=search` with query parameter `q`. External search providers receive the visitor’s search terms. |

The native dialog puts focus in the search field. Press **Enter** to search or **Esc** to close and return to the trigger.

## Upgrading from Pro

Back up the site and install the release ZIP **over the existing module**. The internal name stays `mod_headersearchpro` so Joomla can retain module instances, positions, menu assignments and display settings. The upgrade removes local activation credentials and switches the update feed to GitHub. No activation key is required.

If the old commercial update server does not offer 2.0.0, upload the ZIP manually for this first upgrade. Clear Joomla and browser caches and review any custom layout overrides.

[Update feed](updates/update.xml) · [Changelog](updates/changelog.xml) · [Source files in the release ZIP](https://github.com/JoomTheme-Extensions/HeaderSearchPopup/releases/download/v2.0.0/mod_headersearchpopup-2.0.0.zip)

## Troubleshooting

- **Nothing opens** — Check that the template renders the module position on the current page. Try a visible position and verify the trigger class.
- **No results** — Open **Components → Smart Search → Index** and check that your published content is indexed.
- **Unexpected links open search** — Clear the URL trigger and use a specific CSS selector.

Tested with Joomla 6.2.2, PHP 8.4, Cassiopeia and Atum. For [bug reports](https://github.com/JoomTheme-Extensions/HeaderSearchPopup/issues), include the Joomla, PHP and template versions, the selected mode and steps to reproduce.

[GPL-3.0-or-later](LICENSE) · [JoomTheme Extensions](https://github.com/JoomTheme-Extensions)
