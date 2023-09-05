Welcome to the ACP-520 wiki!
Atlassian Organizations

What is an Atlassian Cloud organization?
An Atlassian Cloud organization is a structural entity for managing:

one or more Atlassian Cloud products,

on one or more sites,

and the users and groups that access them.

An organization may have a single Atlassian product on a single site or multiple products on multiple sites.

Here's an example
👇 The diagram below shows an example of an organization with six (end-user) products across three sites, plus the special “Jira Administration” product in Site 1 and Site 2.


What is the Jira Administration product?

Jira Administration is a special “product” that is automatically added in the background to any site that has one or more products from the Jira family; namely, Jira Work Management, Jira Software, and Jira Service Management. Any site that has one or more of those three products will also have the Jira Administration product listed under Directory > Products in the Admin Hub. 

What’s unique about this is that regular end-users do not see or know that that product is there. It’s used by Jira product admins only and it grants them access to the System menu and other administrative features. 

What is the Atlassian Admin Hub?
[(opens in a new tab)](http://www.trello.com/)

The Atlassian Admin Hub is a hub for individuals with org admin privileges to manage the Atlassian organizations they have access to. It's located at [admin.atlassian.com](http://admin.atlassian.com/).

Here are some more details about the Admin Hub.

Users can be org admins for multiple organizations - It is possible for users to serve as org admins for multiple Atlassian Cloud organizations. In that case, they will see those organizations listed on the Admin Hub and will be prompted to select one of them to manage. 

Access important configurations for an organization on the main navigation bar - Once within an organization, all the important configurations can be accessed via the main navigation bar on top of the page. This includes Overview, Directory, Products, Security, Billing, and Settings.

📝 For the exam, you should know what is located within each of the top-level menu headings (Overview, Directory, Products, Security, Billing,  Settings), and how to navigate from the admin hub to a particular product on a particular site and vice versa

What is an Atlassian account?
[(opens in a new tab)](http://www.trello.com/)

An Atlassian account is your online Atlassian identity that exists independently of the Atlassian products you use or administer.

Explore more details about Atlassian accounts below.

Click to flip


 


 

Creating a new organization
[(opens in a new tab)](http://www.trello.com/)Anyone with an Atlassian account can sign up for an Atlassian Cloud product, and in so doing create a new Atlassian Cloud organization and site. There are links to sign-up or to start a free trial on Atlassian’s product pricing pages. 

Let’s learn about this through an example.

Meet Bob

Bob has an Atlassian account under the email address of his employer: [bob@woozelmania.com](mailto:bob@woozelmania.com).

Bob views the Jira Software pricing page

Under his [bob@woozelmania.com](mailto:bob@woozelmania.com) account, he goes to the pricing page for Jira Software. He sees different subscription plans, including Free, Standard, and Premium.

Bob starts a Standard trial

Bob clicks the link to start a Standard trial and is prompted to enter the prefix of the site name. He enters "woozelmania", assuming it is still available.

The resulting organization, site, & products are created

This begins the process of creating the Jira Software product on the “[woozelmania.atlassian.net](http://woozelmania.atlassian.net/)” site within the new Atlassian Cloud organization named “woozelmania”. 

 

The resulting organization, site, and products are shown below.

Preview unavailable
 

There are several notable events that always occur during this creation process.
[(opens in a new tab)](http://www.trello.com/)All of these configurations can be viewed later in the Admin Hub.

The chosen product is added (Jira Software in this example) to the Products menu.

The special “Jira Administration” product is added in the background. This is because Bob selected one of the Jira family of products. Any site that has a Jira product (Jira Work Management, Jira Software, Jira Service Management) will also have the Jira Administration product

Bob is created as a user under Directory > Users and is granted the org admin role. This is because he is the person who created the new organization, site, and product.

The special “site-admins” group is created under Directory > Groups and includes Bob because he is the org admin.

Additional groups are created and set as default access groups for Jira Software and Jira Administration. These groups follow standard naming conventions based on the chosen product. For example, one of them is called “jira-admins-woozelmania”.

Bob becomes the administrator of his chosen product; namely, a Jira admin. This means he is granted the Product Admin product role for the Jira Administration product, and he is added to the “jira-admins-woozelmania” group.

Configurations within the chosen product
[(opens in a new tab)](http://www.trello.com/)In addition to the configurations you just learned about, the user who creates the new organization and site will see prompts to create or update configurations within the chosen product. 

For example: Since Bob chose Jira Software, he will be prompted to create the first Jira project. 

If he had chosen Confluence, a personal space would be created for Bob and he would be prompted to create another space for his team.

Preview unavailable
Another way to create an organization
[(opens in a new tab)](http://www.trello.com/)Expand the sections below to discover another way to create an organization.

Create an organization without any products

–

It is possible to create an empty Atlassian Cloud organization first, without any products, via the URL https://admin.atlassian.com/o/create. This then prompts the user to verify domains in order to claim their managed accounts and subscribe to Atlassian Access.

Accessing the new site(s)

–

If you are an org admin for an existing site or sites, you will see the site(s) in the “Your site” dropdown. 

 

However, the list in the dropdown will only include sites where the product can be added. 

Let's look at an example
Hal is the org admin for three sites:

[attlassian.net](http://woozle-india.attlassian.net/)  which has Confluence and Jira Software

[woozle-france.atlassian.net](http://woozle-france.atlassian.net/) which has Jira Service Management

[woozle-spain.atlassian.net](http://woozle-spain.atlassian.net/) which has Jira Software

 

When Hal goes to the pricing page and adds Confluence, he will see the sites for [woozle-france.atlassian.net](http://woozle-france.atlassian.net/) and [woozle-spain.atlassian.net](http://woozle-spain.atlassian.net/), but not [woozle-india.atlassian.net](http://woozle-india.atlassian.net/) as that site already has the Confluence product. 

Now for an exam hint!
Hint 1:

Sometimes questions about creating a new Atlassian organization and site are written ambiguously on purpose to test your understanding.

The point of this is to evaluate your understanding of what is created and configured, at a bare minimum, during the sign-up process.

For example, if a question states that “Joseph signed up for a site from a product pricing page” but doesn’t actually identify which one, you cannot assume anything about the product Joseph chose, or its product-specific configurations. The only thing you know is that he chose some product. As a result, an organization, site, and product were created, along with a single user in the directory (Joseph) who became its org admin. Also the “site-admins” group and some product-related groups were created, although you do not know which ones.

 

Sample exam questions