# Endpoint Specification

## Server
### 1. Post requests
- https://url-of-api.com/api/postimage. this api should accept(content-type application/json) the content will be passed in as a body.

```javascript
{
    imageurl: "https://image-url",
    topleft:  20,
    topright: 40,
    bottomleft: 50,
    bottomright; 60
}
```

### 2. Delete requests
- https://url-of-api.com/api/deleteimage this api should accept(content-type application/json) the content will be passed in as a body.
```javascript
{
    imageurl: "https://image-url"
}
```

### 3. Get requests
https://url-of-api.com/api/gettags should this api should return an array of objects containing the image url and the bounding box location.
```javascript
[{imageurl: "https://image-url", topleft:  20, topright: 40, bottomleft: 50, bottomright; 60},{imageurl: "https://image-url2", topleft:  30, topright: 50, bottomleft: 60, bottomright; 70},...]
```




