# API

## Set the provider details from another plugin
Example:
```java
@Override
public void onLoad() {
    FuturePlots.getInstance().getProvider().setDataClient(new DataClient(
            ClientType.MONGODB, new MongoDBDetails(
            "uri",
            "database"
    )));
}
```