
UnReferance Variable:
<andrewray> kapil___: are you asking if you need to delete an object so that you don't have memory leaks? you probably don't
12:38 AM K<kapil___> kapil andrewray: is it automatic?
12:39 AM A<andrewray> kapil___: in javascript, if no running code has a reference to an object, it will be automatically garbage collected
12:39 AM K<kapil___> kapil andrewray: thanks a lot.

Global Variable:
12:40 AM andrewray: is it good to write global variables in javascript?
12:40 AM A<andrewray> kapil___: no, but your code also doesn't have any global variables in it
12:42 AM a global variable is something declared on the top level scope, not inside a function.
         you can also make a global variable inside a funciton by doing (in the browser) window.myGlobal = ...; or (in nodejs) global.myGlobal = ...;

         bind(context) is very useful function.
         little performance is ignorable, so only use javascript.
         keep it simple.
         when use inline-style, use typestyle to fix all css problems.


Every UI state should be mobx observable.
If each element has more then 5 derived components make new component.
Break components in smaller parts(Must)

Global settings:
RouterPart : One Pag Layout/Grid Layout/Tab Layout

Sidebar and Header share same mobx store.

Main site will be simple HTML, CSS and JS. (Semantic UI/Bulma/Bootstrap)

Get Delete Errors
http://guides.rubyonrails.org/association_basics.html#dependent

<kapil___> Kapil Piapliya what is the benifit of hash router. i seen that gmail is using it
8:40 PM <efdee> why kapil___: backward compatibility
8:41 PM kapil___: it works with older browsers that don't support html5 api