Welcome to the place-my-order wiki!

## DoneJS Training

### Links

* http://donejs.com/place-my-order.html
* http://donejs.com/Features.html#section=section_Server_SideRendered
* http://donejs.com/place-my-order.html#section=section_Switchbetweencomponents
* http://www.meetup.com/DoneJS-Silicon-Valley/events/226171530/
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import
* https://gitter.im/donejs/donejs
* https://qunitjs.com/
* http://funcunit.com/
* http://api.rubyonrails.org/classes/ActionController/RequestForgeryProtection.html
* http://docs.slimerjs.org/0.8/differences-with-phantomjs.html
* https://docs.travis-ci.com/



## Console

```javascript
$('body').viewModel();

can.route.attr();
```

```html
<can-import from="place-my-order/loading.component!" />
<can-import from="place-my-order/header.component!" />
<pmo-header page="{page}"></pmo-header>


{{#switch page}}
  {{#case "home"}}
    <can-import from="place-my-order/home.component!"
        can-tag="pmo-loading">
      <pmo-home></pmo-home>
    </can-import>
  {{/case}}
  {{#case "restaurants"}}
    <can-import from="place-my-order/restaurant/list/"
        can-tag="pmo-loading">
      <pmo-restaurant-list></pmo-restaurant-list>
    </can-import>
  {{/case}}
  {{#case "order-history"}}
    <can-import from="place-my-order/order/history.component!"
        can-tag="pmo-loading">
      <pmo-order-history></pmo-order-history>
    </can-import>
  {{/case}}
{{/switch}}
```
