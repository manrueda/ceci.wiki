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

## Extra layers
This two types of layers are really useful but there is no need to have it to work with **ceci**.

### devtools layer
The **devtools  layer** allow to run code in the inspected code very easily, like this:

```js
import ceci from 'ceci/devtools'
// run and reactive are two ways to inject code into the pages (see the doc below)
const {run, reactive} = ceci()
```

### Page Executer module
This module can be used in any layer, contains the `run` and `reactive` to be used from anywhere. This module doesn't run all the bootstrap code that the other layers runs. So this is useful when you have multiple **content scripts**, **event pages** or even **browser actions**.

```js
// run and reactive are two ways to inject code into the pages (see the doc below)
import {run, reactive} from 'ceci/page-executer'
```

## Permissions

**ceci** needs `tabs` and `activeTab` extensions permissions to work, also the **Page Agent** must be accesible from the web using `web_accessible_resources`.

**ceci** will only work with tabs which has permission. Do not execute `run` or `reactive` if you don't have permission to the domain of the tab.

## API

### run

### reactive