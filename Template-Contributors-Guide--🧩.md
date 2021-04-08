**Steel Templates** are base frontends used to build new custom sites. There should only be one Steel Template for any given front-end framework; if one already exists, please contribute to it rather than creating a new one from scratch! 

Current Steel Templates include...
- [steel-template-gatsby](https://github.com/stordahl/steel-template-gatsby)

These templates should meet the following requirements to be officially added to the Steel ecosystem

# Basics

- [ ] Template must be hosted on Github and fit the naming convention — steel-template-{framework}
- [ ] Provide a simple way to connect to both Sanity & Snipcart
- [ ] Keep styling simple, mainly focusing on layout, to provide a good starting point to build a new website
- [ ] The following components...
  - A main shop page 
  - A single product page
  - A header with access/ navigation to the cart
- [ ] *EXPERIMENTAL:* include a steel-config.js file in `/src` that contains the Sanity Project ID & Dataset, as well as the Snipcart Public key & site title. 

# Nice to Have

- [ ] Conditional rendering for different product types (variable products, digital products, etc)
- [ ] Incorporate the CSS custom property based theme system found in [steel-template-gatsby](https://github.com/stordahl/steel-template-gatsby/blob/master/src/styles/globalStyle.js)
- [ ] Create SEO Meta Tags on all pages

## To have your template added...

Simply submit a pull request on this repo adding your template to the list on this page and in the README