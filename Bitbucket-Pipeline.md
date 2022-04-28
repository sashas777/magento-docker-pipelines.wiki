# Enable Pipelines and Set Bitbucket Variables
To configure pipeline, in Bitbucket go to your repository, open "Repository Settings" from the left navigation bar and select Pipelines->Settings->Enable pipelines. 

Then open "Repository Variables" and add at least two variables: MAGENTO_USER and MAGENTO_PASS.
These would be Magento composer keys that can be generated at [Magento Commerce Marketplace](https://devdocs.magento.com/guides/v2.4/install-gde/prereq/connect-auth.html) 

![image](https://user-images.githubusercontent.com/6912470/165829591-1aaf86e2-8a0c-4954-8395-8bc184456d75.png)

You can find more information regarding pipeline at the [Bitbucket Pipeline Official Docs](https://support.atlassian.com/bitbucket-cloud/docs/configure-your-pipeline/)

## Additional repository variables (Optional)
You may need to add more variables in the case where you use a 3rd party modules that require composer authentication. In the most cases you will have these keys at the auth.json file in your Magento 2 root folder. 
After you add a custom variables you will need to make [changes to a pipeline YML File](https://github.com/sashas777/magento-docker-pipelines/wiki/Bitbucket-Pipeline#a-3rd-party-composer-credentials). 

***

# Pipeline For a Composer Module
To setup pipeline: 
1. Copy the example YML file: https://github.com/sashas777/magento-docker-pipelines/blob/master/pipelines/BitBucket_Pipelines/composer_module_bitbucket-pipelines.yml to the Bitbucket repository root.
2. Rename it to bitbucket-pipelines.yml 
3. Make changes if necessary  ([Changes To The YML File](https://github.com/sashas777/magento-docker-pipelines/wiki/Bitbucket-Pipeline#changes-to-the-yml-file))

# Pipeline For a Module Installation And Compilation
To setup pipeline: 
1. Copy the example YML file: https://github.com/sashas777/magento-docker-pipelines/blob/master/pipelines/BitBucket_Pipelines/module_installation_bitbucket-pipelines.yml to the Bitbucket repository root.
2. Rename it to bitbucket-pipelines.yml 
3. Make changes if necessary ([Changes To The YML File](https://github.com/sashas777/magento-docker-pipelines/wiki/Bitbucket-Pipeline#changes-to-the-yml-file))

# Pipeline For a Composer Module And Module Installation, Compilation

1. Copy the example YML file: https://github.com/sashas777/magento-docker-pipelines/blob/master/pipelines/BitBucket_Pipelines/bitbucket-pipelines.yml to the Bitbucket repository root.
2. Make changes if necessary ([Changes To The YML File](https://github.com/sashas777/magento-docker-pipelines/wiki/Bitbucket-Pipeline#changes-to-the-yml-file))

# Changes To The YML File
There are multiple changes that may apply for a pipeline.

## Pipeline trigger

## Add a 3rd Party Composer Credentials
When you use a 3rd party composer module with a custom credentials you will need to add a new line to the bitbucket-pipelines.yml file. 
For example repository variables were CUSTOM_USER and CUSTOM_PASS and a 3rd party composer URL is repo.custom.com:

```
....
          name: Build
          script:
            - composer config --global http-basic.repo.magento.com $MAGENTO_USER $MAGENTO_PASS
            - composer config --global http-basic.repo.custom.com $CUSTOM_USER $CUSTOM_PASS --- The new line with a new keys
            - composer require --dev thesgroup/magento2-testing-framework --no-update
            - composer install --no-suggest --no-ansi --no-interaction --no-scripts
....
 
```

## PHP Version

## Elastic Search Version

## MariaDB Version

## Magento Version