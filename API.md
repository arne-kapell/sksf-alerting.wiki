# API documentation
Base: `/api/`

Body format: JSON

## POST `/realtime-alarm`
### request body:
```
alarm: {
  uid: 0             // optional
  api: "",
  risk: 0,
  source: "",
  message: ""
}
```
### response:
```
{
  success: true,
  uid: 0,
  checklistId: 0
}
```

## POST `/login`
### request body:
```
{
  mail: "",
  password: "",

  error: ""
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
  name: "",
  privileged: false
}
```
### response:
```
{
  success: true,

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
  },

  error: ""
}
```

## GET `/alarms/:limit`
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
      api: "",
      risk: 0,
      source: "",
      message: "",
      checklistId: 0,
      datetime: "2021-11-28T13:11:00.442Z"
    }
  ],

  error: ""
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
      risk: 0,
      system: ""
    }
  ]
}
```

## GET `/checklist/:uid`
### response:
```
{
  uid: 0,
  name: "",
  source: "",
  progress: 0,
  actions: [
    {
      uid: 0,
      content: ""
    }
  ],

  error: ""
}
```

## POST `/checklist`
### request body:
```
{
  name: "",
  source: "",
  actions: [
    {
      uid: 0,
      content: ""
    }
  ]
}
```
### response:
```
{
  success: true,
  checklist: {
    uid: 0,
    name: "",
    source: ",
    progress: 0,
    actions: [
      {
        uid: 0,
        content: ""
      }
    ]
  }
  error: ""
}
```

## PUT `/checklist/:uid`
### request body:
```
{
  name: "",
  source: "",
  progress: 0
}
```
### response:
```
{
  success: true,
  checklist: {
    uid: 0,
    name: "",
    source: ",
    progress: 0
  }
  error: ""
}
```

## DELETE `/checklist/:uid`
### response:
```
{
  success: true
}
```

## GET `/actions/:limit`
### response:
```
{
  actions: [
    {
      uid: 0,
      content: ""
    }
  ]
}
```

## GET`/checklists`
### response:
```
{
  checklists: [
    {
      uid: 0,
      name: "",
      source: "",
      actions: [
        {
          uid: 0,
          name: "",
          function: "",
          info: ""
        }
      ]
    }
  ]
}
```

## GET `/actions/:limit`
### response:
```
{
  actions: [
    {
      uid: 0,
      content: ""
    }
  ]
}
```