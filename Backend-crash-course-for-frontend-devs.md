## How does frontend interact with backend?

- First of all, are you familiar with CRUD operations?

- draw a simple client -- server -- database diagram to explain CRUD if not familiar (look it up)

**10,000 foot view of backend**
- Walkthrough structure of backend (DDB, connected to amplify. But we use Lambda to do writes to DDB and Datastore to do reads. AppSync handles syncing the data/keeping it up to date)
- - What are: Lambda (functions that run), DDB (where data is stored), DataStore (syncs data to phones and lets us read data)
- See Jeremy's backend infrastructure talk if you really want to know more about how backend is set up:
https://drive.google.com/file/d/1Mu0xZuEjzzCdU3A1Mcu4E2JUOsYkOxA2/view?usp=sharing

**Schemas**
- Data is stored as "tables" in the database. It has columns (called fields) and rows entries (called entries)
- Schemas define what format the data can be in. It defines what columns (fields) a table will have. Each field has a type (String, Int, etc.)
- - for example, we could define a table (called a type) that represents a blog post. Each blog post would have its content (a String) and an author (another String). 
- - It would also be helpful to have a way to uniquely identify each post (row) in the table, so each post will have a unique ID (which can be a String, Int, etc. We give it the type "ID" in our schema which can be a String or Int)
- The Schema helps us understand what fields our data will have when we retrieve it from the database

**DataStore**
- Makes data available to the app when the phone is offline (no wifi). Updates data (i.e. what items are borrowed and what's available) when the phone comes back online
- DataStore lets us run Queries (Reads) on our tables using JavaScript
- - Currently, the only query that is supported is getting the whole table. You can't do any other read operations

## TL;DR

### What do I need to know as a frontend dev?
1. Call API endpoints (Amplify API Lambda Functions) to do Writes (Create, Update, Delete)
2. Call the .query() function on DataStore to do Reads.
3. Data is stored in tables. What columns (fields) each table has is defined by the GraphQL Schema. Look at the schema.graphql file to figure out what fields your data will have, and hence what you can do with your data/what data you want, when you retrieve it 

### How do I do that?

**For reading data**

1. Import the DataStore API in any file you want to do Reads (Queries) from the Database
```
import { DataStore } from 'aws-amplify';
```
2. Currently, the only supported Query is to get the whole table (for any of the 5 tables in our schema). See here for how to do that: https://docs.amplify.aws/lib/datastore/getting-started/q/platform/js#reading-from-the-database
3. See here for an example React Native App that calls DataStore. Note that any "mutations" (Update, Delete) operations they do through calling DataStore is not something we will be using. https://docs.amplify.aws/lib/datastore/examples/q/platform/js

(NOT CURRENTLY SUPPORTED). Maybe we will support querying for a row in a table by the ID of that row in the future. Here is how you do it: https://docs.amplify.aws/lib/datastore/data-access/q/platform/js#querying-for-a-single-item