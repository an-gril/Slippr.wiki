Slippr creates websites with a fixed basic format - they are modelled on a magazine format: 
* They have a header - telling you what it is about - common to all pages.
* They have an optional section menu (modelled on magazine sections).
* They have a pages within the sections with content and an (optional) page menu.
* They have a footer with stuff like the copyright message - common to all pages.
* It is easy to carry information from one page to another within a section. 
* Changing sections will set the page to a home page for the new section.

You can omit both menus if you only have one page. (Possibly because you have not written the others yet).
You can omit the section menu if there is only one section. 
You can omit the page menu for sections which have only a single page. 
You can implement the main screen as, or replace the page menu with, a form. (Eg an "About Us" section might
have a contact form in place of the page menu). 

You can take Slippr and add complex functionality only limited by your ability to code in PHP (I am not suggesting this is a good idea).

If you use Slippr to build a site, you typically write a Bash script to deploy it which runs on the server to fetch the code from version control. The Bash script is not covered by the GPL. The licence as vaguely derived from the spoof BSD licence. It says: "you may do what ever the hell you like with this code, including, but not limited to, killing time or making babies, or vice versa, If what you do is immoral or illegal, I did not do it - so don't blame me for it". 

Slippr itself is released under the terms of the GPL2 licence (Google will tell you what that is, if you don't already know). If you modify Slippr, and you think your code might help others, I want to know about it. I may choose to include it, and if I do, I will credit you. The idea of open source is that, if you share your code, we share supporting it. 

If you write code which is invoked by Slippr, its yours. You are welcome to tell me if you want to.