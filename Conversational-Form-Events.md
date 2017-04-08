You can pass in a `cf.EventDispatcher` instance to listen for events of your Conversational Form instance.

```javascript
const eventTarget = new cf.EventDispatcher();
eventTarget.addEventListener(cf.FlowEvents.FLOW_UPDATE, window.onFlowUpdate.bind(this), false);
const cf = new cf.ConversationalForm({
	formEl: document.getElementById("my-form"),
	eventTarget: eventTarget
});

```

All events are [CustomEvents](https://developer.mozilla.org/en/docs/Web/API/CustomEvent), expect the detail object to contain data.


`cf.EventDispatcher()` implements the [EventTarget](https://developer.mozilla.org/en/docs/Web/API/EventTarget) interface

### Events

`cf.TagEvents.ORIGINAL_ELEMENT_CHANGED`

Original tag (dom element) has changed value.
```javascript
event.detail: {
	value: String,
	tag: cf.ITag
}
```
---

`cf.FlowEvents.USER_INPUT_UPDATE`

When ever the UserInput element changes value
```javascript
event.detail: cf.FlowDTO
```
---

`cf.FlowEvents.USER_INPUT_INVALID`

When an error has been registered
```javascript
event.detail: cf.FlowDTO
```
---

`cf.FlowEvents.FLOW_UPDATE`

When ever the flow of Conversational Form is updated
```javascript
event.detail: {
	tag: this.currentTag,
	ignoreExistingTag: this.ignoreExistingTags
}
```
---

`cf.ChatListEvents.CHATLIST_UPDATED`

When the chatlist has been updated
```javascript
event.detail: cf.ChatList
```
---

`cf.ChatResponseEvents.USER_ANSWER_CLICKED`

When user clicks a previous answer
```javascript
event.detail: cf.ITag
```
---

`cf.ControlElementEvents.ON_LOADED` 

When an control element is loaded, like when an control element contains an image.
```javascript
```
---

`cf.ControlElementEvents.ON_FOCUS`

When focus on an control element
```javascript
event.detail: cf.ControlElementVector
```
---

`cf.ControlElementEvents.SUBMIT_VALUE`

When control value has changed, ex. clicking a check-box, radio-button etc.
```javascript
event.detail: cf.ControlElement || cf.OptionButton
```
---

`cf.UserInputEvents.CONTROL_ELEMENTS_ADDED`
When a control element has been added
```javascript
event.detail: cf.ControlElementsDTO
```
---

`cf.OptionButtonEvents.CLICK`
Option element click, normally you would use cf.ControlElementEvents.SUBMIT_VALUE
```javascript
event.detail: cf.OptionButton
```
---

`cf.ControlElementEvents.PROGRESS_CHANGE`
Opload a file, get progress event
```javascript
event.detail: cf.ControlElementProgressStates.BUSY || cf.ControlElementProgressStates.READY || cf.ControlElementProgressStates.READY
```
---

`cf.UserInputEvents.HEIGHT_CHANGE`
When height of input field change
```javascript
	detail: number //this.inputElement.scrollHeight
```

`cf.UserInputEvents.KEY_CHANGE`
```javascript
event.detail: {
	dto: cf.FlowDTO
	keyCode: Number
	inputFieldActive: Boolean
}
```
---

`cf.UserInputEvents.SUBMIT`
On user submits value
```javascript
event.detail: cf.FlowDTO
```
---