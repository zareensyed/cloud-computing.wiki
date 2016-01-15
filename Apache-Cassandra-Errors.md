### Debugging
- check logs/system.log

### Importing Data
- " list index out of range " : check the line, check if you have right number of columns based on the delimiter, escape interfering characters

- Importing large number of records using CQLSH on a 5 node cluster with replication factor of 3 repeatedly have following error.
    - Solution, set write_request_timeout to a greater value: http://stackoverflow.com/questions/30575125/coordinator-node-timed-out-waiting-for-replica-nodes-in-cassandra-datastax-while
    - There was an error restarting, stating it cannot bind to port 9042, the rpc_address was changed back to 0.0.0.0 and the broadcast_rpc_address was updated to the ip of the node, this solved the issue
```
<ErrorMessage code=1100 [Coordinator node timed out waiting for replica nodes'
[responses] message="Operation timed out - received only 0 responses.">
Aborting import at record #1784317. Previously inserted records are still pres
and some records after that may be present as well.

Notes:
    - If you bring down other nodes of the cluster it gives an error "Cannot maintain consistency level of ONE"
    
```
- Importing data in French gave error related to NULL bytes using CQLSH, probably due to some encoding issues:
```
line contains NULL byte                                                                                  │
%d format: a number is required, not NoneType 
```

- Running a select count(*) query gave the error OperationTimedOut: errors={}, last_host=127.0.0.1
    - get an approximate count using nodetool cfstats
```
nodetool cfstats
(check Number of Keys (estimate) line in the output)
See: http://www.planetcassandra.org/blog/counting-key-in-cassandra/
```