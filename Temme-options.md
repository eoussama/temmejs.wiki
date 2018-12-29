# Options
---

Options are what give a hierarchy its identity, and tells Temme what to do with the hierarchy on the parsing process.
The following is a fully sanitized and valid hierarchy object.

```js
{
   temmeIds: [],
   ref: "",
   id: "",
   name: "div",
   classes: [],
   childNodes: [],
   templates: [],
   attributes: {},
   dataset: {},
   content:{
      type: "text",
      value: ""
   },
   from:{
      ref: "",
      mode: "append",
     include:["name", "id", "classes", "attributes", "dataset", "content", "childNodes"],
      exclude:[]
      children: {
         allow: false,
         placement: "after"
      }
   }
}
```