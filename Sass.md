# Template Structure

#### Primary Folders
```bash
├───base/                         # These styles set the base of your applications
├───components/                   # Macro-level components, think widgets
├───layout/                       # Styles that handle the global structure of application
├───modules/                      # Micro-level components, repeatable & re-usable
├───pages/                        # Page specific styles
├───settings/                     # Options for the Sass
├───utils/                        # Utilities to make your development faster & more efficient
└───vendor/                       # Vendor styles
```

#### File Structure
```bash
├───base/
│   ├───reset                     # Reset styles
│   ├───print                     # Base print styles, specific styles will be inline
│   ├───forms                     # Base styles for all form elements
│   ├───type                      # Base styles for headings, paragraphs, lists...etc
├───components/
├───layout/
│   ├───main                      # Styles that apply to the main container of application
│   ├───header                    # Styles that apply to the global header of application
│   ├───footer                    # Styles that apply to the global footer of application
│   ├───nav                       # Styles that apply to the global navigation of application
├───modules/
│   ├───cms/
│   │   └───wordpress             # Default Wordpress helper classes
├───pages/
├───settings/
│   ├───options                   # Sizing variables, Media Query definitions, and other fancy stuff
│   ├───colors                    # Color values used throughout the application
├───utils/
│   ├───functions/
│   │   └───units                 # Function to use em() and rem()
│   ├───mixins/
│   │   └───media-queries         # Media query mixin
│   │   └───js-breakpoints        # Syncs up our CSS Media Queries to work with sassqwatch
│   │   └───rem                   # Mixin for rem sizing
│   │   └───type                  # Mixin to handle font & line-height
│   │   └───modernizr             # Mixin for modernizr feature testing
│   │   └───keyframes             # Cross-browser mixin to help out with animations
│   │   └───placeholder           # Cross-browser mixin to help out with placeholders
│   │   └───responsive-grid       # Starter grid system to get you started
│   │   └───z-index               # A tasty solution for managing all things z-index related
│   ├───extends                   # Contains all your %extends and %placeholders.
│   ├───fonts                     # Contains all your @imports, @font-face, and third-party fonts
│   ├───keyframes                 # Contains all your defined keyframes
│   ├───sprites                   # Contains all your sprite variables and mixins
│   ├───symbols                   # Contains all your custom icon font variables and mixins
│   ├───utilities                 # Utilities to achieve faster & easier development
└───vendor/
```