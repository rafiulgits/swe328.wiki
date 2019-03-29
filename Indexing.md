[Cluster and Non Cluster indexing](<https://stackoverflow.com/questions/1251636/what-do-clustered-and-non-clustered-index-actually-mean>)

***

## Cluster Indexing

A cluster index means telling the database to store the close values actually close to one another on the disk. They can uniquely identify the rows in the SQL table. Every table can have exactly one one clustered index. A cluster index can covers more than one column. By default, a column with a primary key already has a clustered index.

![dictionary](<http://irelandtodaynews.com/wp-content/uploads/2016/09/dictionary-390055_640.jpg>)

### A dictionary itself a table with clustered index. Because all the data physically stored in alphabetical order.

***

## Non Cluster Indexing

Non clustered indexing are like simple indexing of a book. They are just used for fast retrieval of data. Not sure to have unique data.  A non clustered index contains the non clustered index keys and each keys contains the data location pointer. Just a book content index contains the key of a topic or chapter and the page location of that.

![book content index](<https://www.pdfindexgenerator.com/wp-content/uploads/2016/10/toc_sample.jpg>)

### A book content table just remember the content name and its page location.  It is not sure that the data is unique. Because same paragraph or text line or word can be placed many times.

***



