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

## Components

The rest of the page is made up of "components" think of these like page sections, the building blocks of your site. You can make edits to these, move them around, add new ones, delete them, etc etc. To learn more about each individual component check out the reference page.

## Some Common Fields

Each component has fields that allow you to edit and change them. For example this component has two Short Text Fields (the fields labeled HeaderLine1 and HeaderLine2) a Rich Text Editor Field (the field labeled content). 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/text-fields-and-content-fields.png)