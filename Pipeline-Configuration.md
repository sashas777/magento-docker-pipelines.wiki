There are several options on which pipeline script to use based on the tests you want to perform. You may combine a several pipeline configurations as a different steps. 

The pipeline leverages the [Magento Testing Framework](https://github.com/sashas777/magento2-testing-framework) to test a code.
The each pipeline should be set-up with at least two variables: 
- MAGENTO_USER 
- MAGENTO_PASS

These keys can be generated at [Magento Commerce Marketplace](https://devdocs.magento.com/guides/v2.4/install-gde/prereq/connect-auth.html) and should be added as variables at a pipeline settings.
