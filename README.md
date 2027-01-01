# Awesome PowerQuery
{Awesome Works in Progress}

`
Power Query is a data transformation and data preparation engine. Where the 'M'agic happens!
`

## YouTube :tv:
* Kevin Stratvert
  - [How to use Microsoft Power Query ~16min](https://www.youtube.com/watch?v=0aeZX1l4JT4)
* [Curbal - Power Query](https://www.youtube.com/watch?v=dbTvOk1IyNU&list=PLDz00l_jz6zxF_OSmQhWBCVmQOaROoxWj)
* [Pragmatic Works](https://www.youtube.com/user/PragmaticWorks/search?query=Power+Query)
* [Power Query Jumpstarter](https://www.youtube.com/watch?v=7Vn6uOxcAc0&list=PLHYaVuyjhcqyYD7qss7lsFVBLf8B_zZrx) - Brian Grant
* Goodly
  - [Power Query Tricks n Tips](https://www.youtube.com/playlist?list=PLr7RyN24TvNaQPHeViV3koJrZR_U7UhD4)
* Microsoft Power BI
  - [Power BI Dev Camp March Intro to M Programming](https://www.youtube.com/watch?v=BsgOU9eeCBg)


-----
## Learning

### Power Query Docs
* [Power Query - Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/?products=power-query&source=learn)
* [Power Query for Excel Help](https://support.microsoft.com/en-us/office/power-query-for-excel-help-2b433a85-ddfb-420b-9cda-fe0e60b82a94) ⭐

### The Power Query user interface
* [The Power Query editor user experience](https://learn.microsoft.com/en-us/power-query/power-query-ui#the-power-query-editor-user-experience)
* [Using the Applied Steps list](https://learn.microsoft.com/en-us/power-query/applied-steps)
  - Rename (F2); Add Description => // in the M Code; Parametrization
* [Using the Queries pane](https://learn.microsoft.com/en-us/power-query/queries-pane)
  - Comments; Folders; Order

### Data types
* [Data types in Power Query](https://learn.microsoft.com/en-us/power-query/data-types)
* [4 Ways to Fix Date Errors in Power Query + Locale & Regional Settings 📺 ~10min](https://www.excelcampus.com/powerquery/power-query-date-errors-settings/)
* [ISO 8601 - Date and time format](https://www.iso.org/iso-8601-date-and-time-format.html) - YYYY-MM-DD e.g., 2022-09-27 18:00:00.000

### Transform Columns
* [Rename columns](https://learn.microsoft.com/en-us/power-query/rename-column)
* [Fill values in a column](https://learn.microsoft.com/en-us/power-query/fill-values-column) - Fill up, Fill down, Replace values, Filter
  - Ghost columns e.g., Empty columns in excel
* [Replace values and errors](https://learn.microsoft.com/en-us/power-query/replace-values)

### Add Columns
* Column from examples
  - [Add a column from examples](https://learn.microsoft.com/en-us/power-query/column-from-example)
  - [Blown AWAY by Column From Examples in Power Query 📺](https://www.youtube.com/watch?v=BSmmNgO_EOU)
* Index Column
  - [Add an index column](https://learn.microsoft.com/en-us/power-query/add-index-column)
  - [Create Index Column By Group in Power Query 📺 ~10min](https://www.youtube.com/watch?v=_PBX3RPXxHw) - BI Gorilla

### Transform Tables
* [Set up your header row](https://support.microsoft.com/en-us/excel/get-started/set-up-your-header-row) - Use first row as headers
* [Unpivot columns](https://learn.microsoft.com/en-us/power-query/unpivot-column)
* [Working with duplicate values](https://learn.microsoft.com/en-us/power-query/working-with-duplicates)
* [Filter a table by row position](https://learn.microsoft.com/en-us/power-query/filter-row-position) - Keep/Remove top/bottom rows

### Combine Data
* [Merge](https://learn.microsoft.com/en-us/power-query/merge-queries-overview)
* [Append queries](https://docs.microsoft.com/en-us/power-query/append-queries) - The append operation creates a single table by adding the contents of one or more tables to another.
  
### Splitting
* Delimeters with more than one character e.g., ;;
  
### Consolidation
* [Grouping or summarizing rows](https://learn.microsoft.com/en-us/power-query/group-by) - Grouping; Aggregating

  


### Dates and Times
* Deal with differnt date regions
  
### JSON
* [How to Parse Custom JSON Data using Excel](https://theexcelclub.com/how-to-parse-custom-json-data-using-excel/)

### Remove Duplicates
* [Keep The Most Recent Entry](https://www.excelguru.ca/blog/2016/05/25/keep-the-most-recent-entry/) - Ken Puls (May 2016)
* [Remove Duplicate Doesn’t Work in Power Query for Power BI](https://radacad.com/remove-duplicate-doesnt-work-in-power-query-for-power-bi-here-is-the-solution)

### Splitting
* [Split by line breaks in Power Query](https://www.excelguru.ca/blog/2015/10/16/split-by-line-breaks/)
  * Ref. Line feed: #(lf), Carriage return: #(cr), Tab: #(tab)
* [When is a space not a space? When Power Query Clean Fails 📺](https://www.youtube.com/watch?v=61qnHOcXvLs); [When Is a Space Not a Space?](https://help.analyticsedge.com/article/when-is-a-space-not-a-space/)

### Images
* [Embedding Images in Power BI using Base64](http://sqljason.com/2018/01/embedding-images-in-power-bi-using-base64.html) - sqljason.com

### Web
* [Handling 404–Not Found Errors With Web.Contents() In Power Query And Power BI](https://blog.crossjoin.co.uk/2016/08/09/handling-404-not-found-errors-with-web-contents-in-power-query-and-power-bi/)

### Errors and Diagnostics
* [4 Ways to Fix Date Errors in Power Query + Locale & Regional Settings](https://www.excelcampus.com/powerquery/power-query-date-errors-settings/) - Jon Acampora (April 2020)
* [Awesome Way To Log in Power Query M Using Diagnostics.Trace](https://blog.learningtree.com/awesome-way-log-power-query-m-using-diagnostics-trace/) - Dan Buskirk (June 2016)
* [Viewing Error Messages For All Rows In Power Query](https://blog.crossjoin.co.uk/2014/12/22/viewing-error-messages-for-all-rows-in-power-query/) - Chris Webb (December 2014)

### M Language
* [Power Query M formula language](https://docs.microsoft.com/en-us/powerquery-m/)
* [Quick tour of the Power Query M formula language](https://docs.microsoft.com/en-us/powerquery-m/quick-tour-of-the-power-query-m-formula-language)
* [IF Statements](https://www.myonlinetraininghub.com/power-query-if-statements) - myonlinetraininghub.com
* [Dynamic M query parameters ](https://docs.microsoft.com/en-us/power-bi/connect-data/desktop-dynamic-m-query-parameters)

### Best Practices
* [Best practices when working with Power Query](https://docs.microsoft.com/en-us/power-query/best-practices)


## Microsoft Learn
* [Clean, transform, and load data in Power BI](https://learn.microsoft.com/en-us/training/modules/clean-data-power-bi/?source=najielkotob) ⭐

-----

## Data Modeling
* [Understand star schema and the importance for Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
* [From Flat File To Data Model 📺 ~11min](https://www.youtube.com/watch?v=vjBprojOCzU) - Guy in a Cube

-----

## Articles
* [Value from previous row, using List.Range](https://exceltown.com/en/tutorials/power-bi/powerbi-com-and-power-bi-desktop/power-bi-data-sources/power-query-get-value-from-previous-row/) - exceltown.com
* [Power Query Skills Apply to Excel, Power BI and SSAS Tabular](https://sqlserverbi.blog/2017/12/04/power-query-skills-apply-to-excel-power-bi-and-ssas-tabular/)
* [Comparing ‘null’ values in Power Query](http://excel-inside.pro/blog/2018/05/17/comparing-null-values-in-power-query/)
* [Power Query tips for every Power BI Developer](https://towardsdatascience.com/power-query-tips-for-every-power-bi-developer-da9ebd3dcd93) - Nikola Ilic
* [Using M to dynamically change column names in PowerQuery](https://exceed.hr/blog/using-m-to-dynamically-change-column-names-in-powerquery/) - Krešimir Ledinski (October 2020)

-----

## Blogs
* [Chris Webb's BI Blog](https://blog.crossjoin.co.uk/) - Chris Webb
* [Power Query](https://www.powerquery.io/) - powerquery.io

-----

## Tools and Add-ins
* [Power Query Formatter](https://powerqueryformatter.com/) - Beautify your Power Query (M-Language) Code with Power Query Formatter 
* [Power Query SDK](https://marketplace.visualstudio.com/items?itemName=Dakahn.PowerQuerySDK) - A Power Query language service for Visual Studio
* [Power Query Source (SSIS)](https://docs.microsoft.com/en-us/sql/integration-services/data-flow/power-query-source)
* [M-Functions](https://github.com/Softwaretrain/M-Functions) - Power Query functions for Persian (Jalali) dates, Iranian national codes, number to words and table reconciliation.

-----

## Power Query Online
* [Visual Data Prep](https://powerbi.microsoft.com/en-us/blog/announcing-visual-data-prep-general-availability-diagram-view-in-power-query-online/)




