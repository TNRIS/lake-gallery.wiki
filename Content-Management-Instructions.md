
# Lake Gallery Content Management

The Texas Lake Gallery application permits users to navigate the various lakes around the state and view the 'story' of each lake. The content of each lake story is derived from numerous tables within an Amazon RDS Postgres database. The tables used to edit and manage the content for each story include the narrative **Story Content**, **Lake Statistics**, **Significant Events**, and **Historical Aerial Links**.

With the proper credentials, the content tables can be accessed and managed by visting:

`lake-gallery.tnris.org/admin`

After logging in, each table can be edited by selecting it from under the 'Database Tables' -> 'Map' sub-header. Editing within the admin console is a direct connection to the database which the production application is reading. Therefore, any edits or changes of any kind to the tables within this console will have an immediate and direct effect to the production application. **Proceed with caution.**

---

## Story Content

The most important table. Each lake is 'disabled' (grayed out) within the application until it has a record within the Story Content table. Once a record is created and saved to the database for a lake, the lake will be 'enabled' and available for users to access the lakes' story from the navigation pages and the header dropdown of lakes. It may take up to 1 hour for the lake to appear blue and clickable within the map (the Carto layers the map is accessing are on a 1 hour scheduled sync with the database).

The Story Content table will contain 1, and only 1, record for each lake. The minimum required form fields to create a record are the **Lake** (chosen from the dropdown), **Summary** (a general, paragraphed description of the lake), and **History** (a paragraphed narrative history of the lake). Additionally, there are 3 separate pages which will render has individual sections in the story; each with their own options for a page navigation word, header, and text content. You also have the option to upload pictures to be used within the various text blocks throughout each section of the story.

Use the story of Lake Travis as an example for a properly completed form.

#### Additional Page Options
* nav - a single word. This word will appear as a link representing the section as a page within the horizontal navigation bar across the top of the story.
* header - the emboldened title of the page appearing before any content.
* photo main - one of two optional pictures which can be uploaded and explicitly utilized within the text/content.
* content - the text block and actual content of the page. will include any paragraphed text/narrative, reference to uploaded pictures, links, and listed sources. 
* photo - two of two optional pictures which can be uploaded and explicitly utilized within the text/content.

#### Uploading Pictures
For any 'photo' option on the form, you can click `Choose File` to upload a picture to use mixed within the textual content. These pictures do not automatically render, but instead must be intentionally added to the textual content (see next section of this wiki). 

Selected files are uploaded to an S3 bucket within the Amazon Cloud and made accessible to the app via a designated URL. After a chosen file is selected, you will need to click 'Save and continue editing' at the bottom of the form to actually upload the photo, display the designated URL, and then utilize said URL in the text/content and render the picture.

Uploaded picture will display on the form to the right of the 'Choose File' button. Under the picture, the designated URL will display as it should be referenced within the text/content.  You will copy and past this URL when adding it to the text.

To change/overwrite a picture, click 'Choose File', select a picture, and then click 'Save' at the bottom of the form. To delete a picture, click the checkbox labelled 'Clear' and then click 'Save' at the bottom of the form.

#### Writing Text/Content Blocks
The page text/content is rendered with HTML. This permits greater control to you and other content managers to format and organize the page according to the desired outcome.
* Paragraphs - Text paragraphs must be designated with surrounding `<p>` and `</p>` tags. This declares the chunk of text as an individual paragraph with space before and after the text.
  * Example:
```
<p>
There once was a lake and all through the land; this lake was special and it had many friends. It was born in the early 19th century and still lives to this day. It hosts dinner on Thursdays for its' boater friends.
</p>
```
  * Pictures - Uploaded pictures can be added to the text in between paragraphs (between the previous closing `</p>` tag and the next paragraph's opening `<p>` tag). Pictures will be added within a container (conceptually) designated with opening `<figure>` and closing `</figure>` tags. Inside of these container figure tags, first we can add the picture with the `<img class="picZoom" src="<uploaded photo url>" />` tag (no separate closing tag needed). Secondly, add the picture caption tags (whether adding a caption or not) as `<figcaption>` and `</figcaption>` while populating any desired caption text between them.
  * Example:
```
<figure>
<img class="picZoom" src="https://lake-gallery-static.s3.amazonaws.com/media/Lake Travis/buchanan1936.jpg" />
<figcaption>This is some optional caption text.</figcaption>
</figure>
```
* Sources - Noting sources for the content of the story is suggested at the end of the text/content for the page. They should be listed within a container (conceptually) designated with opening `<sources>` and closing `</sources>` tags. Inside of these container sources tags, each source can be listed with the single tag `<br />` at the end (`<br />` creates a new line, ultimately stacking each source in the list). The last source listed does not need the new line tag. It is also suggested the first item within the container sources tags deliberately be `Sources: <br />` to serve as a header to the sources list.
  * Example:
```
<sources>
Sources:<br />
http://www.hillcountrynews.com<br />
https://texashistory.unt.edu/<br />
http://kxan.com/blog/2010/04/07/tom-miller-dam-turns-70/ <br />
Image: https://en.wikipedia.org/wiki/Stovepipe_Johnson
</sources>
```
* External Links - Within text paragraphs, picture captions, or listed sources, you can easily add hyperlinks to external webpages by wrapping the link text with `<a href="<link url>" target="_blank">` and closing tag `</a>`.
  * Example:
```
<a href="https://en.wikipedia.org/wiki/Stovepipe_Johnson" target="_blank">Adam Rankin Johnson</a>
```
  * Example:
```
<p>
One of the most famous movies in history is <a href="https://en.wikipedia.org/wiki/The_Wizard_of_Oz_(1939_film)" target="_blank">The Wizard of Oz</a>. My favorite part of the movie is the ending... when it stops. The credits are fantastic.
</p>
```

---

## Lake Statistics

The Lake Statistics table will contain 1, and only 1, record for each lake. Creating a record for a lake within the Lake Statistics table will automatically add the 'Statistics' page to that lakes' story. Only the specific statistics from the lakes' Lake Statistics form will appear on the 'Statistics' page. The minimum required form field to create a record is **Lake** (chosen from the dropdown).

Complete the form with whatever statistics are available. Populating a statistic under either 'General Statistics' or 'Dam Statistics' header will automatically render said header on the Statistics page for the lake and list the populated statistics below. They can be updated or removed at any time by editing and saving the form for this record.

Some noteworthy statistics:
* Wdft link - this is the URL for the lakes' current conditions page from the Water Data For Texas website. Populating this field with the proper URL will automatically display the current conditions chart from WDFT and make it a link to the said page.
  * Example:
```
https://waterdatafortexas.org/reservoirs/individual/travis
```
* Discharge capacity - this is an open text field which populates a paragraph within the story HTML. This means the content of this field will be injected between `<p>` and `</p>` tags. See the Story Content section of this wiki above to read about the paragraph tags.
  * `<br />` tags can be used if you would like to display a stacked list.
  * List style bullets can be added with the syntax: `&bull;`
  * External links are permitted by using `<a href="<link URL>" target="_blank">` and `</a>` tags to surround the link text (see the Story Content section above).

---

## Significant Events

The Significant Events table contains records of individual High and Low notable water level events. It can contain a limitless number of significant events with each being a new record in the table. If any records (high or low) exist for a lake, they will be rendered within a chart in the lakes' story content under the Statistics page. If the lake hasn't been added to the 'Lake Statistics' table, the page will still be created and populated with the significant events charts.

For every significant event to be charted, add a record to this table. The minimum required form fields to create a record are the **Lake** (chosen from the dropdown), **Event type** (chosen from dropdown), **Date** (chosen from calendar tool or entered with format: '<4 digit year>-<2 digit month>-<2 digit day>'), and **Height** (number). Optionally, if adding a low event, you can populate a period of drought years in the text field **Drought**. After adding, choose 'SAVE'.

---

## Historical Aerial Links

The vast majority of Historical Aerial Links will be uploaded in bulk. The following is documentation for the sake of editing existing records or adding new links individually.

The Historical Aerial Links table contains records of individual raster services of historical aerial imagery for each lake. It can contain a limitless number of historical aerial links with each being a new record in the table. If any records exist for a lake, they will be rendered in the bottom right corner of the map within the overlay slider bar represented by the year of the historical imagery.

All 3 fields **Lake** (chosen from dropdown), **Year** (the 4 digit year the imagery was photographed), and **Link** (URL of the historical aerial raster service) are required to add/edit a record to the Historical Aerial Links table.