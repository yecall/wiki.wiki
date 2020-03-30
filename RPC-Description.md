## Table of Contents
- [Node RPC](#node_rpc)
- [mining_getJob](#mining_getJob)
- [mining_submitJob](#mining_submitJob)
- [Switch RPC](#switch_rpc)
- [mining_getJob](#mining_getJob)
- [mining_submitJob](#mining_submitJob)

## Node RPC

### mining_getJob
Get a job (a template with an unknow work_proof which should be provided by a miner later)

#### Request:

- method: mining_getJob
- params: 

#### Response:
```json
{
  "jsonrpc": "2.0",
  "result": {
    "digest_item": {
      "authority_id": "5FA9nQDVg267DEd8m1ZypXLBnvN7SFxYwV7ndqSYGiN9TTpu",
      "difficulty": "0x5454c33af10ff0482071255b2da8a8b3bf0ecffd174328fe2ea845b614fca",
      "timestamp": "0x16cfaecae07",
      "work_proof": "Unknown"
    },
    "hash": "0x78d5ec86c23d919ba2a3e7cd89b4beb46df610d6657f36f93d542d52b05503ca",
    "header": {
      "digest": {
        "logs": [
          "0x002802000000000004000000"
        ]
      },
      "extrinsicsRoot": "0x33b7e62651d349231b4f3d38f376d243cd38699357abcb523ece589c43ed7850",
      "number": "0xcc0",
      "parentHash": "0x00012c5a7696e8ee61f69afc94044b27fe24bc57495dbeb8ef1afb49a8b093e1",
      "stateRoot": "0x4ac0b2fd5f59a87011dd9ad6973fb17a3fe6ce014b8cdfddf1eaa59e0bec9afc"
    }
  },
  "id": 1
}
```

### mining_submitJob
Submit a job (a mining result with a **nonce** or **multi** work_proof)

#### Request:

- method: mining_getJob
- params: 
  - job result

nonce proof
```json
{
	"digest_item": {
		"work_proof": {
			"Nonce": {
				"extra_data": "0x010203040506",
				"nonce": "0x400"
			}
		}
	},
	"hash": "0x2f9f279997f6da548ad0aebddf3d8f6ff5e5ff292042f1df4b23cd406f486c40"
}
```
or multi proof
```json
{
	"digest_item": {
		"work_proof": {
			"Multi": {
				"extra_data": "0x010203040506",
				"merkle_proof": ["0xa2cc122f493aeba2620bbb28597a097abace9b06f2e694aee28957f658cb2fc1", "0x8438b0d941bcc7a33e296f07393103e83e31c603897de881e869a3e60c516412"],
				"merkle_root": "0x150bb6eaccbbe063541a313834a1a9e8ead4c3247a9c164197fed7b15a535386",
				"nonce": "0x400"
			}
		}
	},
	"hash": "0x57efb2dc0ef47406971fd8ac71a4d004cc91fc90794c54702a5f164ed959433a"
}
```

#### Response:
```json
TODO
```

## Switch RPC

### mining_getJob
Get a job
#### Request:

- method: mining_getJob
- params: 

#### Response:
```json
TODO
```

### mining_submitJob
Submit a job

#### Request:

- method: mining_getJob
- params: 
  - job result

```json
TODO
```

#### Response:
```json
{}
```