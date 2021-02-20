# Section Components

Sections Components are used to create pages. Below is a reference for each component.

## Parallax

A parallax is an image that goes the entire length of the webpage. It also has the effect of moving a little slower than the scrolling on the webpage. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/parallax.png)

This component has just one field, a media field. jpeg or jpg are the best format for this component. You generally want to keep your file size under 1 mb (but probably over 200kb) and more wide images are better for these. Its a good idea to use these between sections (and as page headers).

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/parallax-form.png)

## Heading With Content

A heading with content has an italic heading and content below it.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/header-and-content.png)

This component has a two fields. A text field for the header and a rich text editor for content where you can use markdown. These are generally used for page intros off the main page. These can also be used elsewhere to simply display information.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/header-content-form.png) 

## Intro With Cta

This is used on the homepage right now, but could be used other places as well it has a large title, some content, and then a call to action that could include several buttons.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/intro-with-cta.png)

This component has several fields. HeaderLine1 controls the italic text, while HeaderLine2 controls the large block text. Content controls the text below, and is a rich text editor field so you can use markdown. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/intro-with-cta-form.png)

This component also has a cta field where you can add buttons. These buttons have a text field for the button text. They also have a url and file field. Neither are required, but your button will be pretty stupid is you don't have either. If you choose url clicking that button will take you to that page. You can use just a slash (like /blog) for internal parts of your website. You can also use a full url for external links. There's also a file field. You can upload a document here and clicking the button will download the file. If you have both a url and a file, the file will override the url. You can add, delete, and rearrange the order of the buttons.