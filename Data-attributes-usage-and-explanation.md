##data-wp-source
`data-wp-source` **Required:** Yes

This is attribute will identify the which blog to fetch, it takes blog id or blog link

**Example**: Use blog id
```html
// 98941271 is my block id
<div data-wp-source="https://public-api.wordpress.com/rest/v1.1/sites/98941271/">
```

**Example**: Use website url

```html
// getcontentfrom.wordpress.com is my blog url
<div data-wp-source="https://public-api.wordpress.com/rest/v1.1/sites/getcontentfrom.wordpress.com">
```


##data-wp-element
`data-wp-element` **Required:** Yes

This attribute will take the the content type

**Example**: Fetch 1 specific post (post id = 10)
```html
<div data-wp-element="posts/10">
```
**Example**: Fetch all posts. ([data-wp-layout](#data-wp-layout) is required to render multiple items)
```html
<div data-wp-element="posts">
```

##data-wp-template
`data-wp-template` **Required:** Yes

The properties in the post that you want to render
[Available post properties](https://developer.wordpress.com/docs/api/1.1/get/sites/%24site/posts/%24post_ID/)
**Examples:** Define template
```html
<h1 data-wp-template="title"></h1>
<div data-wp-template="content"></div>
```

##data-wp-options
`data-wp-options` **Required:** No

Use `&` to separate each parameter. 
[Available query parameters](https://developer.wordpress.com/docs/api/1.1/get/sites/%24site/posts/)

**Examples:** List multiple posts
```html
// search posts that match api and return 2 posts
<div data-wp-element="posts" data-wp-options="search=api&number=2">

// Get a list of post under 'demo' categoory and list all of them
<div data-wp-element="posts" data-wp-options="category=demo">
<div data-wp-layout=list></div>
```

**Examples:** List most recent post

```html
// Get posts under the category under demo
// this case without use layout, it means only display 1 post
<div data-wp-element="posts" data-wp-options="category=demo">
<h1> data-wp-template="title"></h1>
```


##data-wp-layout
`data-wp-layout` **Required:** Yes (When rendering more than 1 posts)

```html
// displaying a list of post and <ul> and <li> is required format
<div data-wp-element="posts" data-wp-options="search=api&number=2">
    <ul data-wp-layout="list">
        <li>
            <h1 data-wp-template="title"></h1>
            <img data-wp-template="featured_image"></img>
        </li>
    </ul>
</div>
```
