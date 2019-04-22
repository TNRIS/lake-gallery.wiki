# 2019 Lakes of Texas Application Updates 

## Lakes of Texas Landing Page

### Purpose
The user will be able to explore TWDB’s Texas Reservoirs at a statewide extent. 
Included on the page will be:
    • Statewide gray base map 
    • Aggregated pins to identify reservoirs  
    • Drop down to navigate by lake name
    • Link to About page
**Please refer to the mock-ups of the new site, found at the bottom of this document.

### Mock Up Specifications
This section is intended to provide further detail regarding data, and functionality specifications for each numbered update item on the graphic mockup.
    
    1. Update URL, Header, and About page with final name
        a. Function: 
        b. Data: “Lakes of Texas”, https://lot.tnris.org?

    2. Add a “Feedback” or “Comment” link in the about page. 
        a. Function: Allows users to provide suggestions, stories, or questions. 
        b. Data: Can we create a custom form like Texas Imagery Service? 

    3. Add a “FAQ” section to the About page. 
        a. Function: Allows users to browse commonly asked questions about Lakes of Texas.  
        b. Data: 

    4. Update splash screen to show “how-to” 
        a. Function: When user first visits site, splash screen appears and shown screenshot of home page and is provided with a short set of instructions for navigating the site. 
        b. Data: 

    5. Add a “What’s New” section to the splash screen.
        a. Function: Users will be able to see what new info/reservoirs/features are available. 
        b. Data: 

    6. Add “Acknowledge” section to About page. 
        a. Function: Users can view the page to see which entities, and how these entities, have contributed or provided feedback that is used to improve the site. This section should be located below the Data Sources Section. 
        b. Data: 

    7. Create a custom ‘Lakes of Texas’ Logo 
        a. Function: Custom logo will replace Water Board Logo in top left of Navigation bar and favicon on browser tab. 
        b. Data: Working with Chris to create custom logo.

    8. Remove Region boundary layer from home page and “Regions” dropdown from Navigation options. 
        a. Function: User will no longer be able to view Water Planning Regions layer or have the option to select regions from “Regions” dropdown in right hand side of Navigation Bar. When viewing the home page users will see gray base map with aggregated points representing lakes/dams. 
        b. Data: 

    9. Add point symbols to display lakes at statewide level
        a. Function: Add point symbology over center of for each reservoir. Points will be regular point symbology, blue in color (Hex color #F29D27, polygon and points should be the same blue), scalable and if possible, we would like aggregated points to be proportional. When a user clicks a point or polygon, lakes’ name will appear. 
        b. Data:

    10.  Aggregated point symbols to display lakes at statewide level
        a. Function: Points will be aggregated at 150 km, statewide. Aggregation of points breaks at 50 km, at this level blue lake polygons should become visible and points disappear. 
        b. Data:

    11. Labels for lakes will include hover labels and static labels 
        a. Function: When a user hovers over a dam point/polygon at any scale larger than 20 km, a hover label should appear to show the lake name(s) represented by that point. Once at 20 km the points symbology disappears, and lakes are represented with blue polygon. At 20 km lake name labels should be static. Would like to keep the same font and color of current labels.  
        b. Data: 

    12. Remove light blue shadows from lake polygons  
        a. Function: Lake polygons should show as a solid blue polygon; transparent buffers should be removed. 
        b. Data: 

    13. Remove grey polygons for inactive lakes.   
        a. Function: Lakes that do not have story content created will not be represented on the map. Only ‘active’ lakes with published stories should be represented with blue pin/polygon.
        b. Data: 

    14. Add “Texas” button for state extent 
        a. Function: “Texas” button will function as a home button to return user to statewide extent. Could be placed on right hand side of Navigation Bar, replacing “regions” dropdown, or add new button, with state silhouette, just below (+/-) zoom buttons. 
        b. Data: 

    15. User must click point, polygon or dropdown to select lake and view lake story
        a. Function: Click point, polygon or use dropdown to select and view lake story. Once a lake has been selected, map should orient to fixed extent. There will be a 1 or 2 second delay before orientation occurs.  
        b. Data: 

## Individual Lake Pages

### Purpose
The user will be able to explore historical imagery for each Texas lake/reservoir as well as its history, statistics and additional lake information. 
Included on the page will be:
    • the lake name 
    • a lake history and statistics section 
    • TWDB links to surface water’s lake pages 
    • Map showing lakes full extent (imagery)
    • Time slider to allow viewing of available historical layers 
    • Layers table of contents 
    • “Lake Extent” button to return to lakes full extent 
    • Zoom (+/-)  buttons 
    • Dropdown for all lakes by name 
    • “Texas” button to return to statewide view 

### Mock Up Specifications
This section is intended to provide further detail regarding data, and functionality specifications for each numbered update item on the graphic mockup.
    1. Remove excess layers from map and from data sources section of about page
        a. Function: Remove all additional layers from Layer Table of Contents (boat ramps, hazards, parks, etc…) Only layers that should be available in TOC are the lake polygon layer, dam points layer, Texas Imagery Service (not selectable but contains link to Texas Imagery Service page), and available historical layers. 
        b. Data: 
            i. https://tnris.org/texas-imagery-service/
            ii. Base Imagery: Texas Imagery Service source credit should be listed as such.

    2. Table of Contents will remain expanded on desktop and collapsed when app is being viewed on mobile or other device. 
        a. Function: Layers TOC should be expanded with all layers visible when in story mode.  
        b. Data: 

    3. Add historical imagery layers to Layer Table of Contents and remove the time slider
        a. Function: Time slider will no longer appear in the bottom right of page, historical imagery layers will now be in the Layer TOC. We would like to add data.tnris.org links to the historical collections in the TOC. Only one layer may be selected and visible at a time. If historic layer is selected, imagery swiper appears for use. 
        b. Data: 

    4. Add originator to historical imagery layers in Layer TOC. 
        a. Function: Users will be able to view historical collections in the Layer TOC as Originator-Year with hyperlinks to collection on data.tnris.org so they can read any metadata about the collection and potential download.  
        b. Data: 

    5. Add layer for dam points location to Layer Table of Contents 
        a. Function: Points should be available in the TOC. Will be simple point symbology, orange in color, and located at the center of the dam. 
        b. Data: 

    6. Replace “Home” button with symbol to represent full lake extent 
        a. Function: Remove house symbol from “Lake Extent” button and replace with custom lake symbol. Symbol will be meatball with lines. When you hover over the button “Lake Extent” text pops up to show what buttons function.  
        b. Data: Working with Chris to create lake extent symbol. 

    7. Add “Texas” button for state extent 
        a. Function: “Texas” button will function as a home button to return user to statewide extent. Could be placed on right hand side of Navigation Bar, replacing “regions” dropdown, or add new button, with state silhouette, just below (+/-) zoom buttons. 
        b. Data: 

    8. Reservoirs will have a .25 mile buffer, to which the fixed extent for that lake will be set
        a. Function: When a user is viewing a Lake story, the maximum extent for the map will be limited to the .25 mile buffer of the lake polygon. Historical imagery layers can be selected at this scale or zoomed in. User can pan and zoom, but only to this designated extent. If user pans away from or zooms past this extent, historical layers should automatically be turned off. 
        b. Data: 

    9. If a historical layer is turned on, swipe bar appears
        a. Function: Only one historical layer can be turned on at a time, if a historical layer is selected then the Imagery Swiper appears at the center of the map. 

    10. Set fixed extent for historical imagery based on lake extent 
        a. Function: Historical imagery layers can be selected at this scale or zoomed in. User can pan and zoom, but only to this designated extent. If user pans away from or zooms past this extent, historical layers should automatically be turned off. 

    11. Remove the words “Story Map” from Lake Name Header  
        a. Function: Header for lake story section should just be the lake name, remove “Story Map” text from header. 
        b. Data: 

    12. Add links to JZ’s surface water pages
        a. Function: 
        b. Data: 

    13. Change lake story column background color to blue/grey. Make color changes to text as well. 
        a. Function: 
        b. Data: We would like to keep these colors for our color scheme. 
            i. Primary: #2F4857
            ii. Secondary: #D9D9D9
            iii. Alternative:  #F29D27
            iv. Story Text: #FFFFFF
            v. Lake polygon outlines and points: #5692D1

    14. Create ledger of lakes to track statistics for lakes that do not have WDFT link 
        a. Function: This is an internal ledger to track updates for lakes that do not have WDFT links. Can we code a monthly/quarterly notification routine to email us with updates about which lakes need to be reviewed?
        b. Data:

    15. Build in Web Analytics to each page to track usage. 
        a. Function: 
        b. Data: 

Please see mock ups below:

Mock-up images show rendering of revised and improved user experience.

Updates & Bug Fixes to Existing LoT Application Pages

    1. Bug: Lake Travis. Imagery extents are not standard. Some images show and others don’t at same scale. Need to fix 1980 and 1960 imagery. 