## [POST] /api/post
create a new post for logged in user...

### Authentication
required

### Sample Request
```
{
    post : {
        title: 'Good Morning Everyone',
        photo: 'abc/def.jpg',
    }
}
```

### Sample Response
```
{
    code: 200,
    message: 'New Post successfully created...',
    post_id: '5acee426a5a59611e2d73480'
}
```