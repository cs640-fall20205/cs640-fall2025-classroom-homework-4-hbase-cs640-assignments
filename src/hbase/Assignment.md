# Assignment 4 - Columnar Databases and HBase

## 7in7 - HBase - Day 1

### Part 1 - Interactive Reading

Read Day 1 and work through the examples in the chapter.
Save your final database in a directory `day1` as follows.

```
./save.bash wiki day1
```

You can use the same script to save your database between work sessions.
But you cannot save over an existing save. So use temporary names like:
`day1a`, `day1b`, etc. You can use the `./load.bash` script to restore
an empty database from a saved state.

Here are some additional tips:

* Skip **Configuring HBase**.
* Begin with the last command on p57: `version`.
* p59 - Do not run these in the shell, which is Ruby.
    These are illustrative examples in python.
* p64 - The last example is split over 2 lines. `hbase>` and `hbase*` are
    not part of the command.
* I have not been able to use the colons inside of quotes in the hbase commands. If they don't work with the colon, try them without.
* The command to allow unlimited  versions is:

`alter 'wiki', {NAME => 'text', VERSIONS => 2147483647 }`

### Part 2 - 7in7 - HBase Day 1 - Find

1. Figure our how to use the shell to do the following:

    * Delete individual column values in a row:

        ```
        delete 'wiki', 'page1', 'text:'
        ```
        ![alt text](image.png)

    * Delete an entire row

        ```
       deleteall 'wiki', 'Home'
        ```


2. Bookmark the HBase API documentation for the version of HBase you’re using.

    ```
    https://hbase.apache.org/book.html#shell
    ```

### Part 3 - Create a family database

#### Step 1 - Create an hbase table that represents a family.

Specifically, you should have column families for the following:
* personal information: names of family members and birthdays
* favorites: foods and vacation locations
* location information: addresses including street, city, state, and zip. and phone numbers

Place the Hbase code to create the families below:
```
create 'family', {NAME => 'personal', VERSIONS => 1}, {NAME => 'favor ites', VERSIONS => 5}, {NAME => 'location', VERSIONS => 1}

```

#### Step 2 - Load five rows of data.
Make sure to have at least one row with more than one favorite food and at least one row with more than one favorite vacation location. Place the Hbase code below:
```
put 'family', 'ahmed:ali',    'personal:name',        'Ali Ahmed'
put 'family', 'ahmed:ali',    'personal:birthday',    '1991-03-14'
put 'family', 'ahmed:ali',    'favorites:food1',      'biryani'
put 'family', 'ahmed:ali',    'favorites:vacation1',  'Murree'
put 'family', 'ahmed:ali',    'location:street',      '42 Canal View St'
put 'family', 'ahmed:ali',    'location:city',        'Lahore'
put 'family', 'ahmed:ali',    'location:state',       'Punjab'
put 'family', 'ahmed:ali',    'location:zip',         '54000'
put 'family', 'ahmed:ali',    'location:phone',       '042-3555-0199'

put 'family', 'ahmed:sana',   'personal:name',        'Sana Ahmed'
put 'family', 'ahmed:sana',   'personal:birthday',    '1993-07-22'
put 'family', 'ahmed:sana',   'favorites:food1',      'karahi'
put 'family', 'ahmed:sana',   'favorites:vacation1',  'Hunza Valley'
put 'family', 'ahmed:sana',   'favorites:vacation2',  'Skardu'
put 'family', 'ahmed:sana',   'location:street',      '42 Canal View St'
put 'family', 'ahmed:sana',   'location:city',        'Lahore'
put 'family', 'ahmed:sana',   'location:state',       'Punjab'
put 'family', 'ahmed:sana',   'location:zip',         '54000'
put 'family', 'ahmed:sana',   'location:phone',       '042-3555-0110'

put 'family', 'ahmed:ayesha', 'personal:name',        'Ayesha Ahmed'
put 'family', 'ahmed:ayesha', 'personal:birthday',    '2015-09-10'
put 'family', 'ahmed:ayesha', 'favorites:food1',      'chicken nuggets'
put 'family', 'ahmed:ayesha', 'favorites:food2',      'mangoes'
put 'family', 'ahmed:ayesha', 'favorites:vacation1',  'Islamabad Zoo'
put 'family', 'ahmed:ayesha', 'location:street',      '42 Canal View St'
put 'family', 'ahmed:ayesha', 'location:city',        'Lahore'
put 'family', 'ahmed:ayesha', 'location:state',       'Punjab'
put 'family', 'ahmed:ayesha', 'location:zip',         '54000'
put 'family', 'ahmed:ayesha', 'location:phone',       '042-3555-0111'

put 'family', 'ahmed:kamran', 'personal:name',        'Kamran Ahmed'
put 'family', 'ahmed:kamran', 'personal:birthday',    '1963-01-20'
put 'family', 'ahmed:kamran', 'favorites:food1',      'haleem'
put 'family', 'ahmed:kamran', 'favorites:food2',      'nihari'
put 'family', 'ahmed:kamran', 'favorites:vacation1',  'Swat Valley'
put 'family', 'ahmed:kamran', 'favorites:vacation2',  'Kumrat'
put 'family', 'ahmed:kamran', 'location:street',      '18 Clifton Block 5'
put 'family', 'ahmed:kamran', 'location:city',        'Karachi'
put 'family', 'ahmed:kamran', 'location:state',       'Sindh'
put 'family', 'ahmed:kamran', 'location:zip',         '75500'
put 'family', 'ahmed:kamran', 'location:phone',       '021-3589-0144'

put 'family', 'ahmed:nadia',  'personal:name',        'Nadia Ahmed'
put 'family', 'ahmed:nadia',  'personal:birthday',    '1965-10-15'
put 'family', 'ahmed:nadia',  'favorites:food1',      'chapli kebab'
put 'family', 'ahmed:nadia',  'favorites:vacation1',  'Kaghan Valley'
put 'family', 'ahmed:nadia',  'favorites:vacation2',  'Hunza'
put 'family', 'ahmed:nadia',  'location:street',      '18 Clifton Block 5'
put 'family', 'ahmed:nadia',  'location:city',        'Karachi'
put 'family', 'ahmed:nadia',  'location:state',       'Sindh'
put 'family', 'ahmed:nadia',  'location:zip',         '75500'
put 'family', 'ahmed:nadia',  'location:phone',       '021-3589-0145'


```
![alt text](image-1.png)
#### Step 3 – Create HBase queries for the items below.

Place the Hbase code **and the results** after each query.

**Query 1:** Get complete information for a specific family member.
```
get 'family', 'ahmed:nadia'
```
![alt text](image-2.png)

**Query 2:** View only personal information for all family members.
```
scan 'family', {COLUMNS => 'personal'}
```
![alt text](image-3.png)
**Query 3:** Get the name, favorite foods, and vacation locations for one family member.
```
get 'family', 'ahmed:kamran', {COLUMNS => ['personal:name', 'favorites','location']}
```
![alt text](image-4.png)
**Query 4:** Get a range of at least two family members.
```
scan 'family', {STARTROW => 'ahmed:ali', STOPROW => 'ahmed:kamran'}
```

![alt text](image-5.png)

**Query 5:** Get the addresses for all family members.
```
scan 'family', {COLUMNS => ['location:street', 'location:city', 'location:state', 'location:zip']}
```
![alt text](image-6.png)

**Query 6:** Get the names of family members who like a specific favorite food (e.g., pizza).
```
scan 'family', {COLUMNS => ['personal:name', 'favorites:food1'], FILTER => "SingleColumnValueFilter('favorites','food1',=,'binary:chapli kebab')"}
```
![alt text](image-7.png)

**Query 7:** Create a vacation preference list with names.
```
scan 'family', {COLUMNS => ['personal:name', 'favorites:vacation1', 'favorites:vacation2']}
```
![alt text](image-8.png)

### Part 4 - 7in7 - Day 3 - Wrap Up

Read Day 3 - Wrap Up. Then answer the following.

1. List the pros of HBase as described in our text.

    ```
    - Hbase provide strong integration with the Hadoop ecosystem for batch analytics.
    - Hbase give us the high write throughput and append friendly storage optimized for time series data.
    - Hbase built-in versioning of cells feature enables historical reads and data recovery.
    ```

2. List the cons of HBase as described in our text.

    ```
    - It requires careful setup, configuration, and monitoring.
    - Sometimes it lacks SQL support and secondary indexes out of the box.
    - It required up-front design around access patterns to achieve good performance.
    ```


### 7in7 - Day 2 - OPTIONAL

OPTIONAL - You may safely skip Day 2.

This section contains a code-heavy example of loading a large amount
of data into your HBase database. If you feel like a challenge and are
interested, feel free to work through it.

If you do this section, please **do not** use ./save.bash to save
your database, because it may become very large.

So if you are ready for the challenge, below are some instructions to
help you along. Good luck!

1. Download and extract the source code for the text: https://pragprog.com/titles/pwrdata/seven-databases-in-seven-weeks-second-edition/

2. Drag the following files into 02_hbase/local/scripts on GitPod.
    * source_code/02_hbase/import_from_wikipedia.rb
    * source_code/02_hbase/create_wiki_schema.rb

3. Start your database.

4. Run the following to create the wiki table.

    ```
    ./shell.bash create_wiki_schema.rb
    ```

5. Now you should be able to run the command below.
    BEFORE YOU DO... be ready to press CTRL+C to stop the process. This
    command will load a lot of data very fast.

    ```
    curl https://dumps.wikimedia.org/enwiki/latest/enwiki-latest-pages-articles.xml.bz2 | bzcat | ./shell.bash import_from_wikipedia.rb
    ```

6. After it appears to be working, press CTRL+C to stop it.

7. Connect to your database.

8. Run the command below to count the number of
    rows in your 'wiki' table.

    ```
    count 'wiki'
    ```

    Copy and paste the output of this command below.

9. Run the command below to get information about your database's regions.

    ```
    scan 'hbase:meta',{FILTER=>"PrefixFilter('wiki')"}
    ```

    Copy and past the output of this command below.
