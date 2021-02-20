# Blog Post Components

These are components that can be added to a blog post. 

## Cta

This is a button or several buttons (a call to action).

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blogpost-button.png)

The component has a list of buttons you can rearrange, add, and delete. These buttons have a text field for the button text. They also have a url and file field. Neither are required, but your button will be pretty stupid is you don't have either. If you choose url clicking that button will take you to that page. You can use just a slash (like /blog) for internal parts of your website. You can also use a full url for external links. There's also a file field. You can upload a document here and clicking the button will download the file. If you have both a url and a file, the file will override the url.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-post-cta-form.png)

## Embed

This can be used to embed a video or a google form.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blogpost-video.png)

This has just one field for the form embed. You don't want the whole embed code, just the src url:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-post-embed-form.png)

## Image

This is an image with a caption. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blogpost-image.png)

It has two fields. The image should probably be a jpeg or jpg and should be smaller than 600kb.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-post-image-form.png)

## Content

This is just another rich text field editor that can utilize markdown.

