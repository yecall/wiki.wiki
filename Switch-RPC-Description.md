## Table of Contents
- [mining_getJob](#mining_getJob)
- [mining_submitJob](#mining_submitJob)

## mining_getJob
Get a job
### Request:

- method: mining_getJob
- params: 

### Response:
```json
{ "merkle_root": "***", "extra_data": "***", "target": "***" }
```
- `merkle_root` is hex string of 64 characters，
- `extra_data` is hex string
- `target` is hex string of 64 characters

## mining_submitJob
Submit a job

### Request:

- method: mining_getJob
- params: 
  - job result

```json
{ "data" : "***"}
```
- `data` is hex string of 160 characters. First 64 hex characters is field `merkle_root`, then 2 hex characters is length of `extra_data`, 78 hex characters of field `extra_data`, 16 hex characters of field `nonce`

### Response:
```json
{}
```