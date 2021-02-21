# Blog Posts

Blog posts are, well, for creating new blog posts. These are similar to pages in that they also have a draft publish system and they can have components. There are difference though, read on.

## Creating a New Blog Post

You can access the blog post dashboard by clicking on Blog Posts on the sidenav under Collection Types:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-post-nav.png)

You can create a new blog post by clicking Add New Blog Posts. This will open up a new blog post:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/new-blog-post.png)

There are several fields here you can use to create a blog post. The first few are pretty simple:

- The title field sets the title obviously.
- The author will set the author
- HeaderImage is a media field you can use to select an image for the header. You can add a new asset to make the header image or select one from your media library.

The most important field here is the content field. This is a rich text editor so you can use markdown in this field. This will create the actual content for your blog post. Read more about markdown in the markdown section or check out this [guide](https://www.markdownguide.org/).

## Blog Post Components

Like pages you also have the ability to add other components, the selection is a little different for these. Click the plus button to see your options:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-post-add-components.png)

You should then see an array of options:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blog-post-components.png)

Adding  them here will output them after your blog content. However if you want the content component works the same way as the content section above. So if you want you can write some of your blog in the content field add a component then add another content component to continue writing your blog post.

## Saving and Publishing

Like pages you can save a blog post as often as you want without it showing up on the website. Click the save button to save:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/save-a-blog-post.png)

When you save and checkout the blog post on the nav you'll see that it says draft next to it, that means it's not yet published:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/blogpost-drafts.png)

You can click the edit icon (the pencil) and click publish to make the blog post live:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/publish-blogpost.png)

Unlike pages you don't create a route for these, that gets created automatically at /blog/blog-title. There's a special component for pages called BlogLinks that outputs the links to your blogs on a page. 

## Editing a blog post

Editing a blog post is a little complicated. You can click on the edit icon to go back into a blog post to change things. But note that if you do it this way you'll need to click unpublish and then publish for those changes to show up. You can click the copy icon to create a new draft (then you'll only need to click publish to make the changes live). One thing to note is that blog posts are sorted by their published dates so doing it this way will change that date and how it is sorted on the live website. So generally speaking it isn't a good idea to edit blog posts long after they are published. In most cases it should be reviewed and good to go before you publish it.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/edit-copy-blogpost.png)

## Delete a blog post

You can delete the blog post by clicking the delete icon. Note this can not be undone:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/delete-blog-post.png)