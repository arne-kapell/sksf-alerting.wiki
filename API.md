# API documentation
Base: `/api/`

Body format: JSON

## POST `/realtime-alarm`
### request body:
```
alarm: {
    uid: "",
	category: "ddos",
	datetime: "2021-11-28T12:59:43.866Z",
	risk: "medium",
	source: {
		"uid": "",
		"name": ""
	}
  }
```
### response:
```
{
  success: true
}
```