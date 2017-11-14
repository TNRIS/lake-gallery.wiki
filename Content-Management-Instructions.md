
# Lake Gallery Content Management

The Texas Lake Gallery application permits users to navigate the various lakes around the state and view the 'story' of each lake. The content of each lake story is derived from numerous tables within an Amazon RDS Postgres database. The tables used to edit and manage the content for each story include **Historical Aerial Links**, **Lake Statistics**, **Significant Events**, and the narrative **Story Content**.

With the proper credentials, the content tables can be accessed and managed by visting: `lake-gallery.tnris.org/admin`

After logging in, each table can be edited by selecting it from under the 'Database Tables' -> 'Map' sub-header. Editing within the admin console is a direct connection to the database which the production application is reading. Therefore, any edits or changes of any kind to the tables within this console will have an immediate and direct effect to the production application. **Proceed with caution.**

---

## Story Content

The most important table. Each lake is 'disabled' (grayed out) within the application until it has a record within the Story Content table. Once a record is created and saved to the database for a lake, the lake will be 'enabled' and available for users to access the lakes' story from the navigation pages and the header dropdown of lakes. It may take up to 1 hour for the lake to appear blue and clickable within the map (the Carto layers the map is accessing are on a 1 hour scheduled sync with the database).

The Story Content table will contain 1, and only 1, record for each lake. The minimum required form fields to create a record are the **Lake** (chosen from the dropdown), **Summary** (a general, paragraphed description of the lake), and **History** (a paragraphed narrative history of the lake). Additionally, there are 3 separate pages which will render has individual sections in the story; each with their own options for a page navigation word, header, and text content. You also have the option to upload pictures to be used within the various text blocks throughout each section of the story.

#### Section Options
* nav - a single word. This word will appear as a link representing the section as a page within the horizontal navigation bar across the top of the story.
* header - the emboldened title of the page appearing before any content.
* photo main - one of two optional pictures which can be uploaded and explicitly utilized within the text/content.
* content - the text block and actual content of the page. will include any paragraphed text/narrative, reference to uploaded pictures, links, and listed sources. 
* photo - two of two optional pictures which can be uploaded and explicitly utilized within the text/content.

#### Uploading Pictures
For any 'photo' option on the form, you can click `Choose File` to upload a picture to use mixed within the textual content. These pictures do not automatically render, but instead must be intentionally added to the textual content (see next section of this wiki). 

Selected files are uploaded to an S3 bucket within the Amazon Cloud and made accessible to the app via a designated URL. After a chosen file is selected, you will need to click 'Save and continue editing' at the bottom of the form to actually upload the photo, display the designated URL, and then utilize said URL in the text/content and render the picture.

Uploaded picture will display on the form to the right of the 'Choose File' button. Under the picture, the designated URL will display as it should be referenced within the text/content.  You will copy and past this URL when adding it to the text.

#### Writing Text/Content Blocks
