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


```javascript
var mw = 18.016, rStar = 8314.3;
var absoluteHumOutside = null;
document.querySelectorAll(".sensor").forEach(function(el, idx) {
    var temp, hum, id, name;
    name = el.querySelector("h3").innerText;
    id = el.querySelector(".sensor-header > div > h4").innerText;
    temp = el.querySelector("div.sensor-component:nth-child(4) > h4").innerText;
    temp = parseFloat(temp.replace(",", "."))

    hum = el.querySelector("div.sensor-component:nth-child(5) > h4") ;    
    if(hum){
        var cln = hum.parentNode.cloneNode(true);
        hum = hum.innerText
        hum = hum ? parseInt (hum.replace("%","")): hum;
    }

    if (id =='031F8F284595'){ 
        absoluteHumOutside = absoluteHum(hum, temp);
    };
    if(hum){
    cln.querySelector("h5").innerText = "Absolute Luftfeuchtigkeit";
    cln.querySelector("h4").innerText = absoluteHum(hum,temp).toPrecision(3) +" g/m3"
    el.appendChild(cln);

    cln = cln.cloneNode(true);
    cln.querySelector("h5").innerText = "Ziel LF nach Lüften";
    cln.querySelector("h4").innerText = equilibriumHum(hum,temp,absoluteHumOutside).toPrecision(3)+" %"
    el.appendChild(cln);

    cln = cln.cloneNode(true);
    cln.querySelector("h5").innerText = "Taupunkt";
    cln.querySelector("h4").innerText = tauPunkt(hum, temp).toPrecision(3)+" C"
    el.appendChild(cln);


    cln = cln.cloneNode(true);
    cln.querySelector("h5").innerText = "Aufwärmen für 65 %" ;
    cln.querySelector("h4").innerText = warmup(hum, temp, 65).toPrecision(3)+" C"
    el.appendChild(cln);
    
    }
    var measurement = {};
    measurement.name = name;
    measurement.id = id;
    measurement.temp = temp;
    if(hum){measurement.relHum = hum}; 
    console.debug(//temp, hum, id, name, 
        //absoluteHum(hum,temp), 
        //equilibriumHum(hum, temp, absoluteHumOutside),
        //tauPunkt(hum, temp),
        //warmup(hum,temp, 65),
        getHumObject(measurement,absoluteHumOutside,65)
);
})


function getA(temp){
    return temp >= 0 ? 7.5 : 7.6;
}
function getB(temp){
    return temp >= 0 ? 237.3 : 240.7;
}



function SDD(temp){
    return 6.1078 * Math.pow(10,getA(temp)*temp/(getB(temp)+temp)) 
}

function DD(relHum, temp){
    var result = relHum/100*SDD(temp);

    return result;
}

function Cel2Kel(temp){
    return temp + 273.15;
}

function absoluteHum(relHum, temp){
    var result =100000 * mw/rStar * DD(relHum, temp) / Cel2Kel(temp);
    return result; 
}

function tauPunkt(relHum, temp){
    var c =Math.log10(DD(relHum, temp)/6.1078);
    var result =(getB(temp) * c) / (getA(temp) - c);
    return result;
}

function equilibriumHum(relHum, temp, refAbsoluteHum){
     var result =refAbsoluteHum * Cel2Kel(temp) *rStar /(SDD(temp) *1000 * mw  );
     return result;
}

function warmup(relHum, temp, targetRelHum=65){
    var logarithm = Math.log10( absoluteHum(relHum, temp) * Cel2Kel(temp) *rStar /(targetRelHum * 6.1078  * 1000 * mw  ) );
    var result = getB(temp) * logarithm /(getA(temp)- logarithm);
    return result;
}

function getHumObject(measurement, refAbsoluteHum, targetRelHum=65){
     var result = measurement;
     if(measurement && measurement.relHum && measurement.temp){
        result.absoluteHum = absoluteHum(measurement.relHum,measurement.temp); 
        result.dewPoint = tauPunkt(measurement.relHum, measurement.temp);
        result.warmup = warmup(measurement.relHum,measurement.temp,targetRelHum);
        if(refAbsoluteHum){
             result.equilibriumHum =  equilibriumHum(measurement.relHum, measurement.temp, refAbsoluteHum);
        }
     }   
    return result; 
}
```


## Scribble / Single purpose
### get list of authors in console for excel
```javascript
var nodes = $$("#ovaAuthsList > table table table > tbody > tr");for(var index in nodes){var node = nodes.item(index);if(node.childNodes.length>4){console.debug($x("ancestor::table//b",nodes.item(node))[7].innerText,";",$x("ancestor::table//b",nodes.item(node))[6].innerText,";",$x("ancestor::table//b",nodes.item(node))[8].innerText,";",$(":nth-child(1)",node).innerText,";",$(":nth-child(2)",node).innerText,";",$(":nth-child(3)",node).innerText,";",$(":nth-child(5)",node).innerText,";",$(":nth-child(6)",node).innerText,";")}}
```