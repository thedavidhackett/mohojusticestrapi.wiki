# Page Components

Page (or Section) Components are used to create pages. Below is a reference for each component.

## Parallax

A parallax is an image that goes the entire length of the webpage. It also has the effect of moving a little slower than the scrolling on the webpage. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/parallax.png)

This component has just one field, a media field. jpeg or jpg are the best format for this component. You generally want to keep your file size under 1 mb (but probably over 200kb) and more wide images are better for these. It's a good idea to use these between sections (and as page headers).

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

## Video

Video fields display a video with a header. The video is an embed:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/video.png)

The form has three fields. HeaderLine1 controls the italic text and HeaderLine2 controls the large block text

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/video-form.png)

The embedUrl field controls the video. When embedding you don't want to take the full embed code, you want just the url thats in the src field. Here's an example from facebook:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/embed-url.png)

## Header and Lists

Header and lists include a header and then several sections each with their own header and content area. You can use these whereever, they're good for displaying information thats related.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/header-and-lists.png)

This component has several fields. The Header field controls the main heading in italics. The lists section controls the sections underneath. You can add, remove, and rearrange these.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/header-and-lists-form.png)

Each list has its own fields. Its own Header field that controls the subheading in block text and a content area that controls the list. This is actually a rich text editor so you can do more with these little sections than create lists by using markdown.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/list-form.png)

## Archives

Archives are for displaying links to past videos (and can be used for links to other things as well. This probably should only be used on the archives page, but it could be repurposed for another page.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/archives.png)

This component has list of archives that you can add, delete, and rearrange. Each archive has 4 fields. The title controls the large text (which also serves as the link), the info section is for a little more information about whatever the archive is, the url is for the video, the website, etc. The embedUrl is optional. If not used there will be no embed show, however it can be used to display a video. You don't want to put the full embed code, just the src url from the embed code for the video:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/embed-url.png)

## Blog Links

Blog links output all the links for each blog post. This should probably only be used on the blog page. Only if you wanted to output the blog posts elsewhere would it make sense to use on a different page.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-links.png)

The form has one field to determine the order of blog post links:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-links-form.png)

## The Report

The report has a title and content section followed by a pdf embed from flipsnack and a button to download a file. This could be reusable. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/the-report.png)

The report component has several fields. The header field controls the italic text. The content field is a rich text editor field that controls the text below the header and can utilize markdown. The embed url takes a flipsnack embed. You don't need the entire embed code just the src url. 

## Calendar

The calendar is for displaying events. It takes a google calendar embed. The calendar can be updated to show new events.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/events-desktop.png)

This has 4 fields. HeaderLine1 and HeaderLine2 control the title. The embed fields control the calendar. One is for the desktop version and one is for the mobile version. They are the same calendar but you can set the mobile version to default to the agenda view. Note that these only need to src url not the full embed code.

[Read more about embedding google calendars](https://support.google.com/calendar/answer/41207?hl=en). 

## Get Involved

Get Involved is used on the about page, it includes a bunch of info, a call to action, and a google form embed. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/get-involved.png)

It has several fields. Header controls the italic heading, content controls the text below it. Its a rich text editor so you can utilize markdown. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/get-involved-form.png)

It also has buttons that you can add, delete, and rearrange. These buttons have a text field for the button text. They also have a url and file field. Neither are required, but your button will be pretty stupid is you don't have either. If you choose url clicking that button will take you to that page. You can use just a slash (like /blog) for internal parts of your website. You can also use a full url for external links. There's also a file field. You can upload a document here and clicking the button will download the file. If you have both a url and a file, the file will override the url.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/get-involved-buttons.png)

There is also a form intro field for text above the google form embed and a FormEmbed field that controls the form. You don't need to include the entire form embed code, just the src url.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/get-involved-form-embed.png)



