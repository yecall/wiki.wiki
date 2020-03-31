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
{
	"merkle_root": "0xf127e14b1b723d903308b1ab4caa83f4523e1386c42dbfc0567eb3e3e2936406",
	"extra_data": [121, 101, 101, 45, 115, 119, 105, 116, 99, 104],
	"target": "0x1e2a2fe648d32a0cf978900093a6f2b65ded8bd8ac0b203ac995b8ade"
}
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
{
	"data": "0c779eb64a99f3785751e583536a8e143d0a2e383794da91fc31355eb4a38f689c7965652d73776974636830313233343536373839303132333435363738393031323334353637384e87fe0300000000"
}
```
- `data` is hex string of 160 characters. First 64 hex characters is field `merkle_root`, then 2 hex characters is length of `extra_data`, 78 hex characters of field `extra_data`, 16 hex characters of field `nonce`

### Response:
```json
{}
```