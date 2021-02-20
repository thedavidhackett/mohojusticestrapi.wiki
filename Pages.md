# Editing a Page

Something you'll probably be doing often is editing pages. Here are some general steps to take when editing a page. You might also want to check out the component reference sections.

## Use the draft publishing system

To see all of your pages and manage them, click on Pages in the side nav under Collection Types:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/click-on-pages.png)

Once there you'll see a list of your pages with some of its basic info. Strapi uses a draft publish system. This means that you can create new drafts of currently published content and when you're ready publish the new draft (replacing the old one). What this means is that instead of directly editing a page you can create a copy of one, make edits, then publish when you are ready. In order to do this click the copy icon, not the edit icon next to the page you want to edit. We'll edit the home page:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/click-copy-not-edit.png)

## Route and Name

Clicking copy will open up a new draft of that page. Once on it you can see there's two fields at the top called route and name. When editing a page it's unlikely you'll ever need or want to change these, but if you do change the route please note that you will have to change that in the nav as well. The route "/" means the home page: https://mohojustice.com/, the route "/blog" would go to https://mohojustice.com/blog. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/route-and-name.png)

## Components and Component Fields

The rest of the page is made up of "components" think of these like page sections, the building blocks of your site. You can make edits to these, move them around, add new ones, delete them, etc etc. They are reusable so you can use them again and again on a page. To learn more about each individual component check out the reference page.

Let take a look at a component. The one below is called IntroWithCta. Each component has fields that allow you to edit and change them. For example this component has two Short Text Fields (the fields labeled HeaderLine1 and HeaderLine2) a Rich Text Editor Field (the field labeled content). 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/text-fields-and-content-fields.png)

Text fields are easy you, you change the text in the field, it'll change what shows up on the page. Rich Text Editors are similar but more powerful, they make use of a language called markdown to give you more options when editing. In a rich text editor you can create links, add headings, images, make thing bold, or italic. This is not possible in regular text fields, but that's normally because its something that has its style or purpose already set.

Note that sometimes text fields are used for things that don't show up on the page. For example the route field for the page is a text field.

Another common field is a media field, mostly used for pictures, but can also be used for files. In order to change the media you are using you can click on the edit icon on the image:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/editing-an-image.png)

That will give you the option of selecting a replacement image from your library of assets or adding a new image. You can add assets like images and files without using them immediately via the media library.

Some components have "entries", the name each entry may not always make sense, but you can click on each ones caret to see more. These entries are smaller components that can be added, deleted, edited, and rearranged (by clicking on the little six dots at the end and dragging them).

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/components-with-entries.png)


## Adding, Deleting and Rearranging Components

To add a new component scroll down to the bottom of the page and click the plus button:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/where-the-add-component-button-is.png)

This will reveal a menu of all the components you can use, click on a type to add it:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/adding-components.png)

You can also rearrange the order of components by clicking on the up and down arrows next to each one:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/move-a-component.png)

Finally you can delete a component if you'd like by clicking the delete icon next to the component:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/delete-component.png)

## Saving and Publishing

When you are working with a draft you can save it as often as you like without those changes showing up on the actual website. You need to save it before you publish it. You can save it by clicking the save button at the top.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/saving.png)

If you go back to the Pages dashboard you'll see that there is now a "draft" version of that page:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/draft-and-published.png)

There are two "home" pages, one thats published and one that's a draft. The draft is the new version of that page that you created but the new version won't show up on the website yet. Now click on the edit icon for the draft version (not copy): 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/edit-dont-copy.png)

You can now click the publish button, once you click this the new version will go live and take the place of the old version.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/publish.png)

A couple things to note, the changes will take a minute (or so) to show up on the website. If you aren currently viewing the website it's possible that your browsers cache will prevent you from seeing the changes. The fix for this is to open the inspector tools on your browser make sure the cache is disabled and reload the page. Here's some instructions for that for Google Chrome (https://www.technipages.com/google-chrome-how-to-completely-disable-cache), other browsers will differ slightly.

## Deleting Pages and Older Versions

Once you've created a new version of the home page you'll see two pages named "home" on your pages dashboard. You can delete the old version, or if you want you can keep it. It probably doesn't make sense to have more than one older version of a page (it'll just take up needless space in your database and it'll be a little confusing with trying to edit), but you can decide that for yourselves. If you want to delete an older version or if you just want to delete a page period click the delete icon next to it. Note that this cannot be undone!

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/delete-old-page.png)

## What if I accidentally clicked edit instead of creating a new draft

Have no fear! You can edit pages this way, but changes don't show up unless you publish something. So if you want to have those changes show up you'll need to click unpublish and publish again.

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/unpublish-page.png)

Please note that if you make changes to one page or another content type but don't publish it but then publish something else those changes will also show up!

## Adding the new page

Creating a new page is very similar to editing! On the Pages dashboard click the Add New Pages

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/creating-a-new-page.png)

You'll see a new empty page ready to be created:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/empty-page.png)

Give it a name and a route. Make sure the route starts with a / and doesn't have spaces or non-numeric characters. Generally routes are all lowercase and use dashes between words.

**Okay Route Names**
- /new
- /new-page
- /another-new-page
- /newpage

**Not Good Route Names**
- /new page
- /@new
- /&*)*&
- /NewPage (this will technically work but its not covention)

Keep in mind that while you'll be able to access this new page at the given route it'll be hard for users to get to it unless you add it to the nav or have a link to it somewhere else.

You can then add components, save and publish (see above for how to do that). 




