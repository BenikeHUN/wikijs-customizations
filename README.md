# wikijs-customizations

## sidebar-toggle.html

Collapse the left menu on desktop when you want the page full width. There's a
little button in the bottom-left: hover the menu and it shows up, click to open or
close. It remembers what you left it on. On a touchscreen it stays visible (nothing
to hover), and below 960px it gets out of the way and lets the normal mobile menu
do its thing.

Copy theme/sidebar-toggle.html into Admin->Theme->Body HTML Injection, save, refresh.

960px is just where our instance flips to mobile. If yours is different, change the
960/959 in the file.

![open](docs/menu-opened.png)
![collapsed](docs/menu-collapsed.png)
