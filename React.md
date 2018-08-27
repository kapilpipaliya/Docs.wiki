### Is there a recommend way for changing content (not css) based on display screen size?  
NickServToday at 11:48 AM  
https://www.npmjs.com/package/react-media  
CSS media queries for React  


fonts:
https://material.io/tools/icons/?style=baseline  
https://github.com/TeamWertarbyte/mdi-material-ui  
https://fontawesome.com/how-to-use/on-the-web/using-with/react  

NickServToday at 12:52 PM
SSR is extremely complex, in most cases I recommend using an SSR framework  
check out react-snapshot, razzle, next, or gatsby  
I would probably use next personally but I haven't tried razzle  

## ssr
idk in your situation I would probably avoid the requirement as much as possible  
there are other ways to optimize SEO that are much easier  
is there anything specific you need SEO for? especially in terms of SEO  
ZGToday at 12:57 PM

@NickServ i need SSR for Google Search Engine, Also Social(Facebook, twitter, linkedin) sharing purpose

NickServToday at 12:58 PM
personally I would use react-shapshot  
occasionally running it when you need to update social sharing data  
as far as I'm aware SSR isn't necessary for google search  
actually i'd probably use gatsby, anything specific that's too restrictive in it?


BTMToday at 1:03 PM\
+1 for react-snapshot\
Using it for my personal site and it works as advertised on the box ￼\

NickServToday at 1:05 PM\
gatsby is missing some things like eslint and jest integration, but it's not too difficult to set them up yourself\
BTMToday at 1:05 PM\
react-snapshot is used at build time, to generate HTML version of your site\
If your site is highly dynamic, it will not work\
BTMToday at 1:06 PM
It builds .html files for you, that you can then serve of your server.\
E.g. https://szczecinski.eu/lekcja/lekcja2/dekoratory.html which then you can alias in you .htaccess or whatever to resolve without .html extension\
BTMToday at 1:07 PM\
yeah, if you need something for dynamic websites, then you'd rather go with full SSR, either custom, or something like next.js\
