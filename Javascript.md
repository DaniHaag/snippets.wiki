Javascript snippets
-------------------

### javascript tutorial

    * interactive tutorial http://www.codecademy.com/tracks/javascript
    * glossary for tutorial http://www.codecademy.com/glossary/javascript

### encode unsafe text for safe display in HTML
```javascript
var unsafeText ="<p>test</p>"
var div = document.createElement("div")
div.textContent = unsafeText;
var htmlEncodedString = div.innerHTML;
```

### Array to Object
```javascript

//object Array to key value Object
[{key:5, value :2 },{key:7, value :3 }]
  .reduce((agg,el) => {let res = {}; agg[el.key]  = el.value;return agg},{})  // returns {5: 2, 7: 3}
[{key:5, value :2 },{key:7, value :3 }]
  .reduce((agg,{key,value}) => {agg[key]=value;return agg},{})   // returns {5: 2, 7: 3}

//object Array to single element Array
[{key:5, value :2 },{key:7, value :3 }].map(({key})=>key)        //returns [5, 7] using function destructuring
[{key:5, value :2 },{key:7, value :3 }].map(element=>element.key)//returns [5, 7]
[{key:5, value :2 },{key:7, value :3 }]
  .reduce((acc,element)=>{acc.push(element.key);return acc},[])  //returns [5, 7]
[{key:5, value :2 },{key:7, value :3 }]
  .reduce((acc,{key})=>{acc.push(key);return acc},[])  //returns [5, 7]

//get all property names from Object 
Object.keys( {5: 2, 7: 3} ) //returns [5, 7]

//key value Object to Object Array
Object.entries({5: 2, 7: 3})
  .map(([key, value]) => {return {key: key, value: value} }) // returns [{"key":"5","value":2},{"key":"7","value":3}]
// Array of array in Array of objects
[[5, 2],[ 7, 3]].map(([key,value])=> ({key: key, value: value})) // returns [{"key":"5","value":2},{"key":"7","value":3}]

// Array of arrays in key value object
[["5", 2],[ "7", 3]].reduce((agg, [key,value]) => {agg[key]=value;return agg},{}) //returns {5: 2, 7: 3}

//destructuring with deep nesting 
[{key:5, value :{el:2} },{key:7, value :{el:3} }]
  .reduce((agg,{key: keyz,value: { el: value } } ) => {agg[keyz]=value;return agg},{})  //returns {5: 2, 7: 3}

```
### wrap all postmessage calls on the window.
```javascript
var win = window;
win.onmessage = function(){console.debug("afterPost",arguments)};
var temp = temp || window.postMessage;
win.postMessage = function(){
    temp.apply(this,arguments);
    console.debug("beforePost",arguments);
    };
win.postMessage("foobar","*");
```

### poor mans console.

this will append text to the console, if opening up the console is not an option
```javascript
function dbg(msg) {
    if (_debug) {
        var el = document.getElementById("console") ;
        if (!el) {
            el = document.createElement("div");
            el.id = "console";
            document.body.appendChild(el);
        }
        el.innerHTML += msg + "<br />";
    }
}
```
### aggregate data from paged requests (returning json arrays)
```javascript
// PROMISE BASED
//fetchURL
var asyncFunction = param => fetch("https://api.github.com/users/predixdev/repos?type=all&page=" + param)
//variable part of the url
var paramList = [1, 2, 3, 4, 5];
Promise.all(paramList.map(asyncFunction)).then(values => {
        console.log("responses", values);
        return Promise.all(values.map((e, i, a) => e.json()))
    }).then(realVal => Array().concat.apply([], realVal))
    .then(concatVals => {
        console.log("real result", JSON.stringify(concatVals.map((e) => e.name)))
        // do someting with the data
        return concatVals.map((e) => e.name)
    });


//ASYNC AWAIT VERSION
//fetchURL
var asyncFunction = e => fetch("https://api.github.com/users/predixdev/repos?type=all&page=" + e)
//variable part of the url
var paramList = [1, 2, 3, 4, 5];
var responses = await Promise.all(paramList.map(asyncFunction));
console.log(responses);
var dataList = await Promise.all(responses.map(response => response.json()));
var data = Array().concat.apply([], dataList);
// do someting with the data
data.map(e => e.name)
```

### simple json templatimg. In this case it creates browser configurations for selenium grid
```javascript
var controller = {
    templates : {
        ie: {
         "browserName":"internet explorer",
         "version":"%%version%%",
         "platform":"%%platform%%",
         "maxInstances":1,
         "seleniumProtocol":"WebDriver"
      },
        ff: {
         "browserName":"firefox",
         "version":"%%version%%",
         "platform":"%%platform%%",
         "maxInstances":5,
         "firefox_binary":"%%path%%",
         "seleniumProtocol":"WebDriver"
      },
        safari : {
         "browserName":"safari",
         "version":"%%version%%",
         "platform":"%%platform%%",
         "maxInstances":5,
         "seleniumProtocol":"WebDriver"
      },
        chrome: {
         "browserName":"chrome",
         "version":"%%version%%",
         "platform":"%%platform%%",
         "maxInstances":5,
         "seleniumProtocol":"WebDriver",
         "chrome.binary":"%%path%%",
         "chrome.switches":[
            "--allow-file-access-from-files",
            "--disable-web-security",
            "--enable-file-cookies"
         ],
         "chromeOptions":{
            "args":[
               "--allow-file-access-from-files",
               "--disable-web-security",
               "--enable-file-cookies"
            ],
            "binary": "%%path%%",
            "extensions":[
            ]
         }
      }
    },
    model : [
        {name: "ie8", type: "ie", parameters :{platform:"XP",version:"8"}},
        {name: "ff3.5", type: "ff", parameters :{platform:"XP",version:"3.5",path:"E:\\\\Browser - Portable Versions\\\\FirefoxPortable_3.5.11_German\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff7", type: "ff", parameters :{platform:"XP",version:"7",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_7.0.1\\\\Portable_Firefox_7.0.1\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff10", type: "ff", parameters :{platform:"XP",version:"10",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_10.0.2\\\\Portable_Firefox_10.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff16", type: "ff", parameters :{platform:"XP",version:"16",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_16.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff17", type: "ff", parameters :{platform:"XP",version:"17",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_17.0.1\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff18", type: "ff", parameters :{platform:"XP",version:"18",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_18.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff19", type: "ff", parameters :{platform:"XP",version:"19",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_19.0.2\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff20", type: "ff", parameters :{platform:"XP",version:"20",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_20.0.1\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff21", type: "ff", parameters :{platform:"XP",version:"21",path:"E:\\\\Browser - Portable Versions\\\\FirefoxPortable_21.0_English\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff21", type: "ff", parameters :{platform:"XP",version:"21",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_21.0\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff22", type: "ff", parameters :{platform:"XP",version:"22",path:"E:\\\\Browser - Portable Versions\\\\FirefoxPortable_22.0_English\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "chrome23", type: "chrome", parameters :{platform:"XP",version:"23",path:"E:\\\\Browser - Portable Versions\\\\PortableGoogleChrome23\\\\Chrome\\\\chrome.exe"}},	   
        {name: "chrome24", type: "chrome", parameters :{platform:"XP",version:"24",path:"E:\\\\Browser - Portable Versions\\\\PortableGoogleChrome24\\\\Chrome\\\\chrome.exe"}},	   
        {name: "chrome28", type: "chrome", parameters :{platform:"XP",version:"28",path:"E:\\\\Browser - Portable Versions\\\\GoogleChromePortable_28.0.1500.95\\\\App\\\\Chrome-bin\\\\chrome.exe"}},	   
        {name: "chrome29", type: "chrome", parameters :{platform:"XP",version:"29",path:"E:\\\\Browser - Portable Versions\\\\GoogleChromePortableBeta\\\\App\\\\Chrome-bin\\\\chrome.exe"}},	 


        {name: "ie9", type: "ie", parameters :{platform:"VISTA",version:"9"}},
        {name: "ff3.5", type: "ff", parameters :{platform:"VISTA",version:"3.5",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\FirefoxPortable_3.5.11_German\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff7", type: "ff", parameters :{platform:"VISTA",version:"7",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_7.0.1\\\\Portable_Firefox_7.0.1\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff10", type: "ff", parameters :{platform:"VISTA",version:"10",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_10.0.2\\\\Portable_Firefox_10.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff16", type: "ff", parameters :{platform:"VISTA",version:"16",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_16.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff17", type: "ff", parameters :{platform:"VISTA",version:"17",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_17.0.1\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff18", type: "ff", parameters :{platform:"VISTA",version:"18",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_18.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff19", type: "ff", parameters :{platform:"VISTA",version:"19",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_19.0.2\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff20", type: "ff", parameters :{platform:"VISTA",version:"20",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_20.0.1\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff21", type: "ff", parameters :{platform:"VISTA",version:"21",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\FirefoxPortable_21.0_English\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff21", type: "ff", parameters :{platform:"VISTA",version:"21",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\Portable_Firefox_21.0\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff22", type: "ff", parameters :{platform:"VISTA",version:"22",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\FirefoxPortable_22.0_English\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "chrome23", type: "chrome", parameters :{platform:"VISTA",version:"23",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\PortableGoogleChrome23\\\\Chrome\\\\chrome.exe"}},	   
        {name: "chrome24", type: "chrome", parameters :{platform:"VISTA",version:"24",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\PortableGoogleChrome24\\\\Chrome\\\\chrome.exe"}},	   
        {name: "chrome28", type: "chrome", parameters :{platform:"VISTA",version:"28",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\GoogleChromePortable_28.0.1500.95\\\\App\\\\Chrome-bin\\\\chrome.exe"}},	   
        {name: "chrome29", type: "chrome", parameters :{platform:"VISTA",version:"29",path:"C:\\\\Users\\\\Public\\\\Shared Folder\\\\Browser - Portable Versions\\\\GoogleChromePortableBeta\\\\App\\\\Chrome-bin\\\\chrome.exe"}},	 


        {name: "ie10", type: "ie", parameters :{platform:"WIN8",version:"10"}},
        {name: "ff3.5", type: "ff", parameters :{platform:"WIN8",version:"3.5",path:"E:\\\\Browser - Portable Versions\\\\FirefoxPortable_3.5.11_German\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff7", type: "ff", parameters :{platform:"WIN8",version:"7",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_7.0.1\\\\Portable_Firefox_7.0.1\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff10", type: "ff", parameters :{platform:"WIN8",version:"10",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_10.0.2\\\\Portable_Firefox_10.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff16", type: "ff", parameters :{platform:"WIN8",version:"16",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_16.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff17", type: "ff", parameters :{platform:"WIN8",version:"17",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_17.0.1\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff18", type: "ff", parameters :{platform:"WIN8",version:"18",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_18.0.2\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff19", type: "ff", parameters :{platform:"WIN8",version:"19",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_19.0.2\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff20", type: "ff", parameters :{platform:"WIN8",version:"20",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_20.0.1\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff21", type: "ff", parameters :{platform:"WIN8",version:"21",path:"E:\\\\Browser - Portable Versions\\\\FirefoxPortable_21.0_English\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff21", type: "ff", parameters :{platform:"WIN8",version:"21",path:"E:\\\\Browser - Portable Versions\\\\Portable_Firefox_21.0\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "ff22", type: "ff", parameters :{platform:"WIN8",version:"22",path:"E:\\\\Browser - Portable Versions\\\\FirefoxPortable_22.0_English\\\\App\\\\Firefox\\\\firefox.exe"}},	   
        {name: "chrome23", type: "chrome", parameters :{platform:"WIN8",version:"23",path:"E:\\\\Browser - Portable Versions\\\\PortableGoogleChrome23\\\\Chrome\\\\chrome.exe"}},	   
        {name: "chrome24", type: "chrome", parameters :{platform:"WIN8",version:"24",path:"E:\\\\Browser - Portable Versions\\\\PortableGoogleChrome24\\\\Chrome\\\\chrome.exe"}},	   
        {name: "chrome28", type: "chrome", parameters :{platform:"WIN8",version:"28",path:"E:\\\\Browser - Portable Versions\\\\GoogleChromePortable_28.0.1500.95\\\\App\\\\Chrome-bin\\\\chrome.exe"}},	   
        {name: "chrome29", type: "chrome", parameters :{platform:"WIN8",version:"29",path:"E:\\\\Browser - Portable Versions\\\\GoogleChromePortableBeta\\\\App\\\\Chrome-bin\\\\chrome.exe"}},	 
        ],
    applyTemplates : function(){
        var templateResult = [];
        for(var i = 0; i< controller.model.length;i++){
            var templateData = controller.model[i];
            var template = controller.templates[templateData.type]
            var templateString = JSON.stringify(template);
            for (var parameterName in templateData.parameters){
                templateString = templateString.replace(
                 new RegExp("%%"+parameterName+"%%", 'g'), 
                    templateData.parameters[parameterName]
                );
            }
            templateResult.push(JSON.parse(templateString));
        }
        console.debug(templateResult);
        return templateResult
    }
};
JSON.stringify(controller.applyTemplates());
```

# Confluence open all external urls in new tab
```javascript
AJS.$("#content .wiki-content a").filter(function (idx, el) {
    var $el = AJS.$(el);
    console.debug(idx, $el.parents(".toc-indentation").get(0));
    return !$el.parents(".toc-indentation").get(0);
}).each(function (idx, el) {
    var $el = AJS.$(el);
    window.open($el.attr('href'), "_blank");
    console.debug(arguments);
})
```

## mobile hub 

```javascript
var script = document.createElement("script");script.setAttribute('src','https://cdn.jsdelivr.net/gh/DaniHaag/snippets@master/js/src/main/js/mobile-alerts/webpage.js');document.head.appendChild(script);
```


## Scribble / Single purpose
### get list of authors in console for excel
```javascript
var nodes = $$("#ovaAuthsList > table table table > tbody > tr");for(var index in nodes){var node = nodes.item(index);if(node.childNodes.length>4){console.debug($x("ancestor::table//b",nodes.item(node))[7].innerText,";",$x("ancestor::table//b",nodes.item(node))[6].innerText,";",$x("ancestor::table//b",nodes.item(node))[8].innerText,";",$(":nth-child(1)",node).innerText,";",$(":nth-child(2)",node).innerText,";",$(":nth-child(3)",node).innerText,";",$(":nth-child(5)",node).innerText,";",$(":nth-child(6)",node).innerText,";")}}
```