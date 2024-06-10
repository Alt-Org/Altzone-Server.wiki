### How to fetch
In order to fetch data, such as created Clans, registered Profiles and so on, the GET request can be executed. In this API can be two types of the GET requests:

1. Getting list of existing objects (Clans, Profiles)
2. Getting detailed information about one particular object

Depending on the requirements one of the two types can be used. For example, if there is a need to display list with information about existing Clans the first type should be chosen. In case when only one Clan data should be shown, for example, on Clan page, the second type should be chosen. Usually it is obvious what type is more suitable, but it is good to keep in mind, that no unnecessary data should be fetched. This can be managed by using pagination.

The standard forms of the GET endpoint:

1. /collection_name           list of objects ( /clan )
2. /collection_name/object_id one object ( /clan/651d5a500d067b29208403f7 )

Notice, that no body is required for the GET requests, but for some of them Authorization header is needed. All responses have JSON format.


### Pagination
In case, when a list of objects need to be displayed, it is good to evaluate how much these objects is actually required for the page. 