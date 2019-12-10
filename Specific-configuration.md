# Specific configuration of CU Digital Repository

## Helpdesk item copy requests

This feature can be enabled by (according to [DSpace documentation](https://wiki.lyrasis.org/dsdoc6x/using-dspace/authentication-and-authorization/request-a-copy)):

1. commenting out the following line in `dspace/config/spring/api/requestitem.xml`:
 
```
<bean class="org.dspace.app.requestitem.RequestItemMetadataStrategy"
        id="org.dspace.app.requestitem.RequestItemAuthorExtractor">
</bean>
```

and uncommenting the line

```
<!-- HelpDesk to instead get RequestItem emails-->
    <bean class="org.dspace.app.requestitem.RequestItemHelpdeskStrategy" id="org.dspace.app.requestitem.RequestItemAuthorExtractor"></bean>
```
in the same file.

2. adding following configuration properties to `build.properties` in `[dspace.build]` directory:

```
#---------------------------------------------------------------#
#----------------REQUEST ITEM CONFIGURATION---------------------#
#---------------------------------------------------------------#

# Configuration of request-item. Possible values:
# all - Anonymous users can request an item
# logged - Login is mandatory to request an item
# empty/commented out - request-copy not allowed
request.item.type = all
# Helpdesk E-mail
mail.helpdesk = ${mail.admin}
# Should all Request Copy emails go to the helpdesk instead of the item submitter?
request.item.helpdesk.override = true
```

## Warning
When rebuilding DSpace, property `request.item.helpdesk.override = true` is written to `dspace.cfg` file with value `false`. So far, we were not able to trace why this is happening. 

Only way that we currently know of how to make this work is to change this value after rebuild process in `dspace.cfg` file in `[dspace]` directory and restarting tomcat after that.
