# Wiki.js customizations

Small tweaks for our Wiki.js 2.5 instance. Each file here is a snippet you paste
into the admin panel. Wiki.js keeps this kind of setting in its database, not on
disk, so this repo is only a backup and a record of what's currently applied.

## theme/sidebar-toggle.html

Makes the left navigation drawer collapsible on desktop.

![Collapsed and expanded states](docs/sidebar-toggle.png)

- A small toggle button sits in the bottom-left corner. On desktop it shows up when
  you hover over the blue menu; click it to hide the sidebar (content goes full
  width), click again to bring it back. The state is remembered per browser via
  localStorage.
- Touch devices have no hover, so there the button stays visible all the time.
- Below 960px the built-in mobile menu takes over and the custom button is hidden,
  so you never get two hamburgers.

### Install

1. Admin → Theme → Body HTML Injection.
2. Paste the whole file.
3. Save, then hard-refresh (Ctrl+Shift+R).

### Notes

The 960px breakpoint is where this instance switches to its mobile menu. If that
ever changes, edit the `960` / `959` values in the file to match.

Drop a screenshot at `docs/sidebar-toggle.png` and it will show up above.
