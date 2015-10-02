##data-wp-source
`data-wp-source` **Required:** Yes

This is attribute will identify the which blog to fetch, it takes blog id or blog link

Example:
```html
// 98941271 is my block id
<div data-wp-source="https://public-api.wordpress.com/rest/v1.1/sites/98941271/">

// is equivalent to
<div data-wp-source="https://public-api.wordpress.com/rest/v1.1/sites/getcontentfrom.wordpress.com">
```


##data-wp-element
`data-wp-element` **Required:** Yes

This attribute will take the the content type

Example:
```html
// this will fetch the specific post (post id = 10)
<div data-wp-element="posts/10">

// this will return all matching posts
<div data-wp-element="posts">
```

##data-wp-template

