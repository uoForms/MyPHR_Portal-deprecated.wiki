* Convert **GMT** string type to **numeric** date type: 

```javascript
convert(str) {
    var date = new Date(str),
      mnth = ("0" + (date.getMonth() + 1)).slice(-2),
      day = ("0" + date.getDate()).slice(-2);
    return [date.getFullYear(), mnth, day].join("-");
  }

render(){
  return(
    <div>
       {this.convert("Wed, 02 Feb 2005 05:00:00 GMT")}
    </div>
  )
}
```
* Result: 2005-02-02