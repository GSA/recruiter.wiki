## Styles

By default, Recruiter uses the US Web Design Standards form elements and styles. All form element classes are namespaced under `fba-*` ("Feedback Analytics"). These may be customized to match the site where it will appear, either by inheriting the parent site's styles (and removing the USWDS classes) or including style overrides in the `recruiter.js` script itself.

## Copy

All copy included in the form and submission confirmation alert is customizable via variables mapped in Google Tag Manager. They appear at the bottom of `recruiter.js`:
```
```

| Variable | Description |
-----------|-----------
nameLabel | Label for Name input field
