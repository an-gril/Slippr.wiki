Welcome to the Slippr wiki!

I wanted a framework to build very simple websites using Bootstrap. 

Wordpress is massive overkill for what I wanted. I did not find what I wanted, so I made one myself. I expect others are in the same boat - so here is my solution - you are welcome to it!

The requirements it addresses:
* Content is maintained using separate version control from the framework. The framework is on public Github, your/my private code is in a private place (I am a subversion user).
* For read-only, static websites (User contributed content is not supported).
* OS neutral (I use FreeBSD, OpenBSD and Linux, I know others who use OSX, and some people might use Windows - just because I don't know anyone who does, doesn't mean they don't). 
* Server agnostic - I use Apache, Nginx, and OpenBSD's Httpd. I know there are others.

It is not for everyone - it is for a specific group of people, with specific skills:
* I expect users to be able to edit Bash scripts, HTML and PHP.If you can't, then Slippr is not for you! (Editing,
not massive coding projects - even with Wordpress you end up having to do it occasionally).
* I don't do drag-and-drop - I use text mode and version control. I am still supporting websites I wrote 20 years ago. You can't do that with drag-and-drop (ok, you might be able to, but I can't).

Slippr is simple because it has limited capabilities. (I have another framework I use for complex stuff. It took years to develop, and is limited to the niche of "user interfaces for Postgresql"). 
* Slippr is not for complex stuff - Ruby on Rails is not a bad idea, and it works - just not as quick and simple as Slippr!

If you want a website today, and you have the content up your sleeve, you can build your site today using Slippr. 
I recommend managing your content with version control software. If you want a Content Management System, Slippr
is not a CMS. 

I expect developers to develop and test on their workstation before deploying on a server. It is much quicker, and
users won't see your mistakes. Its easy with Linux, BSD or a Mac. I have no idea about Windows. 