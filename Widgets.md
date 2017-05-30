DevTools UI is made up of Widgets, which contain an element. They may also contain CSS and a ShadowRoot.

## Showing a widget

```javascript
var parentWidget = new UI.Widget();
var childWidget = new UI.Widget();
childWidget.show(parentWidget.element);
```
A Widget can be shown on any other Widget's element, or any descendant of a Widget's element.

## Types of Widgets
### SplitWidget
A SplitWidget can have two child widgets and a border between them. The border can be resized by the user.
