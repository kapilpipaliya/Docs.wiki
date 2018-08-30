https://github.com/foxhound87/mobx-react-form/issues/251#issuecomment-291843001
As said on the docs, the set() method is intended to be used for editing fields properties. When updating the nested fields values with set() it update only the existent fields, does not create new fields (like nested array fields elements), for this purpose update() is preferred.

set(value) is just an alias for set('value', value)

Also, as said in the docs sync() is an Event Handler, it accepts a Proxy object, eventually you can pass a value instead because some custom components are doing this.  

no observer hook.  
because hook is loading after actions so it create one extra render.  
 