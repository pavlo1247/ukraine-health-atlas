# Ukraine Health Atlas

Static bilingual GitHub Pages site based on the visual style in the supplied example. The site has separate pages for Overview, Overall DALYs, Causes, Mortality, Life expectancy, Demography, Compare, Methods, Our partners and Contact. The Compare page includes all-cause DALY rates for Ukraine, neighboring countries and Global from the supplied IHME GBD 2023 extract. Forecasts are not included.

## Upload the site

1. Extract this ZIP file.
2. Upload all extracted files and the `assets` folder to the root of your `ukraine-health-atlas` repository. Replace the existing files when asked.
3. Commit the upload. GitHub Pages will publish the changes.

## Edit the templates

- Partner logos are stored in `assets/partners/`; replace those files to update the logos.
- Edit contact placeholders in `contact.html`.
- Page headings and interface text are grouped by English (`en`) and Ukrainian (`uk`) in `assets/translations.js`. Update both languages when changing text.
- Partner and Contact text is in each page file, in matching `data-en` and `data-uk` attributes.
