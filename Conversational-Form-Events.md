You can pass in a `cf.EventDispatcher` instance to listen for events of your Conversational Form instance.

```javascript
const eventTarget = new cf.EventDispatcher();
eventTarget.addEventListener(FlowEvents.FLOW_UPDATE, window.onFlowUpdate.bind(this), false);
const cf = new cf.ConversationalForm(<ConversationalFormOptions> {
	formEl: document.getElementById("my-form"),
	eventTarget: eventTarget
});

```

All events are [CustomEvents](https://developer.mozilla.org/en/docs/Web/API/CustomEvent), expect the detail object to contain data.


`cf.EventDispatcher()` implements the [EventTarget](https://developer.mozilla.org/en/docs/Web/API/EventTarget) interface

### Events

`TagEvents.ORIGINAL_ELEMENT_CHANGED`

Original tag (dom element) has changed value.
```javascript
event.detail: {
	value: String,
	tag: ITag
}
```


`FlowEvents.USER_INPUT_UPDATE`

When ever the UserInput element changes value
```javascript
event.detail: FlowDTO
```


`FlowEvents.USER_INPUT_INVALID`

When an error has been registered
```javascript
event.detail: FlowDTO
```

`FlowEvents.FLOW_UPDATE`

When ever the flow of Conversational Form is updated
```javascript
event.detail: {
	tag: this.currentTag,
	ignoreExistingTag: this.ignoreExistingTags
}
```

`ChatListEvents.CHATLIST_UPDATED`

When the chatlist has been updated
```javascript
event.detail: ChatList
```


`ChatResponseEvents.USER_ANSWER_CLICKED`
When user clicks a previous answer
```javascript
event.detail: ITag
```


`ControlElementEvents.ON_LOADED`
When an control element is loaded, like when an control element contains an image.


`ControlElementEvents.ON_FOCUS`
When focus on an control element
```javascript
event.detail: ControlElementVector
```


`ControlElementEvents.SUBMIT_VALUE`
When control value has changed, ex. clicking a check-box, radio-button etc.
```javascript
event.detail: ControlElement || OptionButton
```


`UserInputEvents.CONTROL_ELEMENTS_ADDED`
When a control element has been added
```javascript
event.detail: ControlElementsDTO
```


`OptionButtonEvents.CLICK`
Option element click, normally you would use ControlElementEvents.SUBMIT_VALUE
```javascript
event.detail: OptionButton
```


ControlElementEvents.PROGRESS_CHANGE
// opload a file, get progress event
		detail: ControlElementProgressStates.BUSY || ControlElementProgressStates.READY || ControlElementProgressStates.READY

UserInputEvents.HEIGHT_CHANGE
// when height of input field change
	detail: this.inputElement.scrollHeight

UserInputEvents.KEY_CHANGE
	detail: <InputKeyChangeDTO>
		dto: FlowDTO
		keyCode: Number
		inputFieldActive: Boolean

UserInputEvents.SUBMIT
// on user submits value
```javascript
event.detail: FlowDTO
```