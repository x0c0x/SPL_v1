1. View which IPs have the most peer connections.
```spl
index=asset_summary source=summary_conn_allowed
| eval src_ip=src, dest_ip=dest
| stats count dc(dest_ip) as unique_dests sum(bytes_in) as total_in sum(bytes_out) as total_out by src_ip
| sort -unique_dests
```
2. 
