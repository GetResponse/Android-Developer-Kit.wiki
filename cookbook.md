# Usage

In order to use GetResponse SDK you need to obtain API-KEY from your [GetResponse panel](https://app.getresponse.com/manage_api.html).

# Initialization

```java
ApiFactory grApi = new ApiFactory(this, apiKey);

// To see background work between your app and our API simply add this:
grApi.debugMode(BuildConfig.DEBUG);
```

# Available methods
You can find all methods in our [Sample App](https://github.com/GetResponse/Android-Developer-Kit/tree/master/app/src/main/java/com/getresponse/sampleapp/contacts).

Just checkout whole repository and make changes in Config class.


## Contacts
* Add simple Contact
```java
grApi.getContacts().addSimpleContact(campaignName, name, email, callback);
```
* Search contacts by email
```java
grApi.getContacts().getContactsByEmail(campaignName, emailQuery, callback)
```
* Delete contact by ID (which you can retrieve searching for one like in our example app)
```java
grApi.getContacts().deleteContact(contactId, callback);
```

