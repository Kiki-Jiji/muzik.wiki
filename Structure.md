# Structure of the app

The app has been bootstrapped using create-react-app, the [documentation](https://create-react-app.dev/docs/getting-started/) describes the standard layout. 

## Components

All the components of the app are located in src/components. 

### New Components

When creating a new component start by creating a new directory (using pascal case syntax, upper case) in the components folder `mkdir components_name`.
This will contain two files, the code will be contained in a javascript called the components name (pascal case). The other file is a CSS file containing the styling. 

```
cd components
touch ComponentName.js
touch ComponentName.css
```

## Util

This is a folder full of helper functions that are used globally. This directory contains any interactions with API's. 

## Initial Setup

* Added `reset.css` to `public/` and linked to in `index.html`
> A browser’s default styles can interfere with the styles we actually want to apply. That’s why a CSS reset has been devised to provide a consistent base across all browsers.
* Google font Poppins and Work Sans also linked to in `index.html` 
* Directory structure of `src/` changed to include `components/` and `util/`