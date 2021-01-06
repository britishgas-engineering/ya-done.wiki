##### If you want to Click an element inside the shadow Root, please follow the below steps. 

e.g.👇 we have to click the `A` Tag 

![image](https://user-images.githubusercontent.com/25025762/103758364-02b14880-500a-11eb-8843-e168ec07389b.png)

##### 1. To achieve this, we have to first find the shadow root from the shadow host. Choose any selectors of your choice from this [list.](https://github.com/britishgas-engineering/ya-done/blob/666c62d6dd188490b472dd2d67e3454b8cc99022/dist/utils/helperFunction.js#L26)
```js
const shadowRoot = await utils.getShadowRoot.call(this, {locator: `//ns-cta[@href='/help-and-support/bills-and-payments/if-your-bills-wrong']`, locatorType: 'xpath'});
```

##### 2. After this pass the ShadowRoot Element and selector to find the `A`Tag and perform Operation. 

> Find the A Tag: 
```js
const shadowRootElement = await utils.getShadowRootElement.call(this, shadowRoot, {locator: '.nds-cta.text.animated', locatorType: 'css'});
```

> Click the A Tag Directly: 
```js
await utils.clickShadowRootElement.call(this, shadowRoot, {locator: '.nds-cta.text.animated', locatorType: 'css'});
```

##### we have created a function to get the InnerText from ShadowRoot Element as well. It can be used after finding the shadow Root from shadow host.
```js
await utils.getInnerTextOfShadowRootElement.call(this, shadowRoot, {locator: '.nds-cta.text.animated', locatorType: 'css'});
```

