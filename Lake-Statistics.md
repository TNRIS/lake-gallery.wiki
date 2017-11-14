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

[<-- Back to Main Page](home)