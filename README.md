# SweetDude Coffee & Café

Website for SweetDude Coffee & Café, 9763 University Ave, Clive, Iowa.

It is one static page with no build step.

- `index.html`: the page, with its styles and scripts
- `img/`: photos and logo, saved as WebP to load quickly

## Preview

Open `index.html` in a browser, or run a local server:

```sh
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Common edits

All in `index.html`:

- **Hours:** the `H` list near the end of the script, in minutes after midnight, Sunday first. Use `null` for a closed day
- **Menu and prices:** the `full-menu` section, one table row per item
- **Featured drinks:** the list in the `glasses` block, each with its own photo
- **Header photo:** the `big` image. If the new photo has a different shape, also update `R` (width/height) in the script
- **Cream puff flavors:** the `names` list, with matching colors in the `F` list and photos in the `at` list in the script
- **Crepes and waffles:** the `kitchen` section
- **Get cozy frames:** the `wall` list inside the `front` section
- **Christmas touches:** the `festive` line in the script sets the dates (December 1 to January 1, Iowa time)
- **Colors:** `--custard`, `--espresso` and `--berry` at the top of the styles

Photos and logo belong to their owners and are not licensed for reuse.
