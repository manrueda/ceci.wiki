# Welcome to ceci 💅 

**ceci** provides 4 layers to use in your Chrome Extension and allow to execute code in the page's context of different targets.

## Minimal setup

This is the minimal setup necessary to work with **ceci**.

### Page Agent layer

This script is an **Agent** that will take care of all the heavy part of interpretare your code, run it, return values, etc. It's the heart ❤️ of **ceci**

This **Agent** will be injected in every tab that the extension has permissions (by domain) by the **Content Script layer**

The script will implement the **ceci**'s page-agent module, like this:
```js
import ceci from 'ceci/page-agent'
ceci()
```

Normally there is not need to have extra code in this script because **ceci** will take care of everything. But, this script will be executed in the context of the page, you can add helper code here and reuse it in you injected code.

***

### Content Script layer

This `Content Script` will not be injected through `manifest.json`, this file will be injected by the **Event Page layer**

The `Content Script`'s code will implement the **ceci**'s content-script module, like this:
```js

import ceci from 'ceci/content-script'
//URL to the script that implements the ceci's page-agent layer
const pageAgentUrl = 'page-agent.js'

ceciContentScript(pageAgentUrl)
  .then(({run, reactive}) => {
    // run and reactive are two ways to inject code into the pages (see the doc below)
    /*
      Your Event Page's code
    */
  })
```

***

### Event Page layer

You need to configure a `Event Page` in you `manifest.json`, like this:
```json
{
    "background": {
        "scripts": ["event-page.js"],
        "persistent": false
    }
}

```
The `Event Page`'s code will implement the **ceci**'s event-page module, like this:
```js

import ceci from 'ceci/event-page'
//URL to the content-script that implements the ceci's content-script layer
const contentScriptUrl = 'content-script.js'
// run and reactive are two ways to inject code into the pages (see the doc below)
const { run, reactive } = ceci(contentScriptUrl)

/*
  Your Event Page's code
*/

```