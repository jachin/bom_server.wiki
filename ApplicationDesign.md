```
 bom_barcode_reader  ===>  bom_reader.db  ===>  bom_submit
                           (SQLite)                || 
                                                   ||  (ZeroMQ)
                                                   \/ 
        bom_server  <===  bom_server.db  <===  bom_gather
            ||            (SQLite)
(HTTP/JSON) ||  
            \/
       bom_data_viz
```
1. **bom_barcode_reader**

   1. reads barcodes (via barcode scanner)
   2. writes data to bom_reader.db SQLite database

2. **bom_submit**

   1. reads oldest row from bom_reader.db SQLite database
   2. submits data to **bom_gather** via ZeroMQ
      - on failure response, try again
      - on success response, delete row from bom_reader.db

3. **bom_gather**

   1. listens for data via ZeroMQ
   2. Writes data to bom_server.db SQLite database
      - on failure, respond with error
      - on success, respond with success

4. **bom_server**

   1. Accepts data requests via HTTP API
   2. Reads bom_server.db SQLite database
   3. Returns data requested as JSON