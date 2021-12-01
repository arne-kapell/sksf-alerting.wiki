# API documentation
Base: `/api/`

Body format: JSON

## POST `/realtime-alarm`
### request body:
```
alarm: {
    uid: 0,
    category: "ddos",
    datetime: "2021-11-28T12:59:43.866Z",
    risk: "medium",
      source: {
        uid: 0,
        name: ""
    }
  }
```
### response:
```
{
  success: true
}
```

## POST `/login`
### request body:
```
{
  mail: "",
  password: ""
}
```
### response:
```
{
  token: "",
  error: ""
}
```

## POST `/register`
### request body:
```
{
  mail: "",
  password: "",
  name: ""
}
```
### response:
```
{
  token: "",
  error: ""
}
```

## GET `/user-info`
### header:
```
Authorization: Bearer {token}
```
### response:
```
{
  user: {
    uid: 0,
    name: "",
    mail: "",
    privileged: false
  }
}
```

## GET `/alarms`
### header:
```
Authorization: Bearer {token}
```
### response:
```
{
  alarms: [
    {
      uid: 0,
      risk: "high",
      source: {
        uid: 0,
        name: "",
        location: ""
      },
      message: "",
      checklistId: 0,
      datetime: "2021-11-28T13:11:00.442Z"
    }
  ]
}
```

## GET `/passenger/information`
### response:
```
{
  count: 1,
  alarms: [
    {
      since: "just now",
      risk: "high",
      system: ""
    }
  ]
}
```