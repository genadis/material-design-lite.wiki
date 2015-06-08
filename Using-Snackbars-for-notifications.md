> Note: This wiki page exists to go with a component that is still in active development. The material provided may not be accurate for the final production component.

Snackbars are the primary way to provide information on an interaction to a user. No JavaScript is provided to help with this, since how you trigger this will be unique to your site. When an action has finished, you should create the element structure and inject it into the DOM. Then, set it to be removed after a generous amount of time.

```javascript
// Since we are not providing an action, this is called a toast.
function createToast(message) {
  'use strict';
  var snackbar = document.createElement('div'),
      text = document.createElement('div');
  snackbar.classList.add('mdl-snackbar');
  text.classList.add('mdl-snackbar__text');
  text.innerText = message;
  snackbar.appendChild(text);
  document.body.appendChild(snackbar);
  // Remove after 10 seconds
  setTimeout(function(){
    snackbar.remove();
  }, 10000);
}
```