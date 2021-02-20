The Nav and Footer are two special content types. There's only one of each of them.

# The Nav

The nav appear at the top of the page, it serves as the main way users can get around your site. It looks like this on the wbsite:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/nav.png)

## Editing the Nav

To start click on the Nav link in the side nav under Single Types:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/nav-dashboard.png)

There are two different components for the nav. Navlinks are for internal links. On the nav above: about, ho-op blog, and Read the Report are all Navlinks. You can edit these by click on one:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/nav-links.png)

The link name is the text that shows up on the nav and the route is where you'll be taken if you click on that link. Obviously the page has to exist for the link to work. You have to have a page at the route /about for the link called About to take you there, otherwise you'll get a 404. You can add new ones by clicking Add New Entry. You can can delete current ones by clicking on the delete icon (the trashcan) you can also reorder by clicking the 6 dots and dragging them. 

The second component for these are the SocialLinks. These are external links for social media. Currently the nav has two, one for instagram and one for facebook. A twitter link could also be added if wanted. There's a select field to choose what icon you want and then a place to put the url for the relevant social media site. Note that you need to put the full url in there for it to work. These can also be deleted and rearranged and added in the same way as the nav links. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/social-links.png)

For saving and publishing please see below.


# The Footer

The footer appears at the bottom of the page. Like the nav it also has links, but this is generally more for external links and other information, not generally for navigating through the site. 

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/footer.png)

## Editing the Footer

The footer has three sections as you can see: Contact, Connect, and Support. Contact is obviously for contact information. The contact links have three sections to edit you might notice some weird things with this one:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/contact-links.png)

The first section selects the icon. That code looks a little strange, but this set up is actually a big advantage because for this section you can choose any Font Awesome Icon, as long as you know the code. If you go to [https://fontawesome.com/](https://fontawesome.com/) and search icons for example a phone you'll see an array of options, click on one and you'll see this. You can copy the code from the <i class="icon-code"></i> section:

![](https://github.com/thedavidhackett/mohojusticestrapi/blob/main/images/font-awesome.png)

The next text field is whatever text you want to appear next to the icon. The third field, url, is the actual url for the the link. Contact links for email and telephone are special. For an email you want to format the link url as mailto:whatever@email.com, for phone links you want the link formatted like tel:3145558080. Here's a [good reference for this](https://wordpress.com/support/links/email-links/). The delete icon next to these can be used to delete one, to rearrange click on the six dots and drag, click add new entry to create a new one.

The Connect section has social links. These social links are the same as the social links for the main nav, see above.

The final component are the Support Links. These are for other organizations that you want to showcase. You can add their logo in the Logo field. The best format for these is a png with a transparent background. This tool can be used to make a pngs background transparent: [https://onlinepngtools.com/create-transparent-png](https://onlinepngtools.com/create-transparent-png). The other field is for the url to that organizations website. Like the other links you can add, delete, and move these around.

# Saving and Publishing

You'll note that these two content types don't have a draft and publish system. This means you don't create a new copy of them that you later publish. However **when you save it won't update the nav and footer on the website**. This is because the website has to be rebuilt with the new changes and that is only triggered when a content if published. So how do you make the changes to your nav or footer live? Are you save hit the unpublish button and then hit publish! Simple as that. 





