* Step 1 (**NOT SENT TO SQLITE**) Parse Packet: 
  * Prepared Stmt name 
  * Query string
  * **# of parameter data types** 
  * **Object ID of data types**
  * Response:
      * ParseComplete

* Step 2 (**NOT SENT TO SQLITE**) Bind:
  * Destination portal name (could be unnamed)
  * Source prepared statement (could be unnamed)
  * # of format codes that follow
  * Format codes (0 for Text, 1 for binary)
  * # of parameter values that follow
  * N values of (length, value)
  * # of result format codes
  * N values of result format codes

  * Response:
    * BindComplete

* Step 3 Describe:
  * 1 byte for mode ('S' or 'P')
  * Name of the prepared stmt or portal operation (could be unnamed)
  * **Response**
    * RowDescription
      * **# of fields**
      * For each of the N fields
        * **Field name**
        * oid of table (0)
        * attr # in the table
        * **oid of field data type**
        * **data type size**
        * type-modifier
        * 0 (text) or 1 (binary)

* Step 4 Execute:
  * Portal name to run (could be unnamed)
  * Max # of rows to return
  * **Response**
    * Data Row
      * # of columns
      * For N columns
        * (length, value)

* Step 5 Sync

  