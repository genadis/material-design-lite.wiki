## How does MDL compare to Bootstrap?

Material Design can replace many parts of Bootstrap. However, it does not intend to feature-match everything Bootstrap offers. Instead MDL intends to implement the components specified by the Material Design specification. This allows it to provide the most comprehensive and accurate solution available.

## How does it compare to existing Material CSS implementations?

<small>Materialize, Material Bootstrap, etc</small>

Material Design Lite is built to be the most minimal implementation of Material Design around. Each component provided undergoes evaluation with every modification against the specification. This ensures that no change is made that deters from Material Design.

## Is it a replacement for Polymer `paper-*` elements?

> Someone more knowledgeable with Polymer, please review this content!

MDL can be used alongside the Polymer element counterparts. Polymer uses the power of Web Components to encapsulate the designs used for those components. MDL does not affect the styling within custom components.

## Should it be used for web sites or applications?

MDL can be used for whatever you wish. So long as it operates using web technology, MDL has the ability to function.

## How does it gracefully degrade?

MDL will degrade to a no-JavaScript experience on IE9. If components require JS to function, such as Layout, these will need to be planned for in development. IE10+ and evergreen browsers are fully supported.

## How does it relate to Web Starter Kit.

> Just an initial attempt at explaining the relationship. Needs review, possibly explaining how WSK is going once MDL is out.

MDL is an evolutionary step from the styleguide provided in Web Starter Kit. The more WSK was used, it became clearer that many developers simply wanted Material Design in their sites. The WSK Styleguide also did not align to Material Design fully, it was simply based on the idea. From the WSK project, MDL was born to try and fill this need for developers. In the process making the implementation as direct as possible to the specification.

## What service does the official CDN use?

The official CDN is hosted using [Google Cloud Storage](https://cloud.google.com/storage/).