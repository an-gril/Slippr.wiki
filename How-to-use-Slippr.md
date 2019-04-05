Follow these five simple steps:

1. Login to your web server
2. Change to the directory where you keep web pages (eg /var/www on Unix) 
3. Do: `****# git clone https://github.com/an-gril/Slippr****`
4. Update your web server config file and reload the server. 
5. Visit the new site. It will explain what to do next. (If it doesn't, start debugging!)

Obviously, you will have to have a domain name and suitable DNS settings. You probably should do that first. 
These days, you will probably also need a certificate, or your browser will moan like hell. Google is
your friend (possibly). 

Yes, I know it requires you to know how to configure your web server and DNS settings. That is true for all web sites, and it is OS specific. Unless you run OpenBSD on Oracle T-series servers, on my Intranet, I probably can't help with that.