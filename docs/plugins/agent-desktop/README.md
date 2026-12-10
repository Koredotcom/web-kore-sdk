# Contact Center Agent Desktop Plugin

Agent Desktop Plugin enables the user to interact with the agent through the bot.

>[!NOTE]
>Contact Center subscription is mandatory for these features to work.

Features supported:
 1. **Audio Calling**: Enables agents to escalate an ongoing chat interaction to a voice call.
    
    ![image](https://github.com/user-attachments/assets/9b5908d9-b6f7-4551-8ab2-dea86b9ee3c1)
    ![image](https://github.com/user-attachments/assets/462d6580-fa94-4957-9480-7c6265e6f9cd)



 2. **Video Calling**: Enables agents to escalate an ongoing chat interaction to a video call.
    
    ![image](https://github.com/user-attachments/assets/d253bd1c-e52f-4a3c-a962-23d17d9b2433)
    ![image](https://github.com/user-attachments/assets/0bc38f66-f744-475f-8263-6e72785877e5)



 3. **Co-browse**: Co-browsing allows agents and customers to interact with the same web page in real time, enabling agents to provide step-by-step guidance through complex tasks or troubleshooting issues. Sensitive data is automatically masked, ensuring privacy and compliance.

    ![image](https://github.com/user-attachments/assets/03bca3df-91aa-40e7-ab12-5eda07979aed)
    ![image](https://github.com/user-attachments/assets/aaee26a2-1137-472c-b07c-97ea712b33c7)



 4. **Screen Sharing**: Enables agents to share their screens with customers during audio or video calls.
    
    ![image](https://github.com/user-attachments/assets/6b05200d-fa49-4bb9-93a3-97e2ed81b9b4)
    ![image](https://github.com/user-attachments/assets/fb370f4c-1daa-4daf-a06f-f1200ca03ee2)







>[!Note]
>When integrated into an iFrame, the SDK's functionality will be confined to that specific frame.

## Installation Sample for Agent Desktop


```js

import { AgentDesktopPlugin } from 'kore-web-sdk';

chatWindowInstance.installPlugin(new AgentDesktopPlugin());

```

### Video call expansion

`enableFullScreenVideoCall` controls how the video call panel expands:

- `true`: Uses the browser Fullscreen API to expand the video call to the full window. Call controls, recording UI, and call notifications remain available.
- `false`: Expands the video call only within the chat widget. This is the default when the option is missing or is not a Boolean.

Native fullscreen requires browser support and a user action. When the SDK is embedded in an iframe, the iframe must allow fullscreen, for example `allow="fullscreen"`.

To expand the video call to the full browser window:

```js
chatWindowInstance.installPlugin(new AgentDesktopPlugin({
  enableFullScreenVideoCall: true
}));
```

To keep the video call expanded within the chat widget:

```js
chatWindowInstance.installPlugin(new AgentDesktopPlugin({
  enableFullScreenVideoCall: false
}));
```

### CoBrowse rejection payload for PII-enabled accounts

`cobrowseV2` is disabled by default. When enabled, the SDK sends the CoBrowse rejection body as a JSON string so it can pass through PII tokenization. KoreAgentAssist restores the rejection to an object before emitting the existing event to Agent Console. Enable this option only after the KoreAgentAssist parser is deployed for the account.

```js
chatWindowInstance.installPlugin(new AgentDesktopPlugin({
  cobrowseV2: true
}));
```

When this option is missing or `false`, the SDK preserves the existing object payload. Other SDK events and CoBrowse actions are unchanged.

When the SDK is embedded in an iframe, include the fullscreen permission:

```html
<iframe src="YOUR_SDK_PAGE_URL" allow="fullscreen"></iframe>
```

## For UMD Installations
<details>

 <summary>Click here</summary>
	<br>
 
1. Include agent-desktop-umd.js in index.html

```js
<script  src="PATH_TO_FILE/plugins/agent-desktop-umd.js"></script>

```
2. Get plugin reference

```js
var AgentDeskTopPlugin = AgentDeskTopPluginSDK.AgentDesktopPlugin;
```
3. Install plugin

```js
chatWindowInstance.installPlugin(new AgentDeskTopPlugin())
```
	
</details>
