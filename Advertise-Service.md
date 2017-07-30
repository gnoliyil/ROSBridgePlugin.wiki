It is possible to advertise service for external service clients in ROS bridge. First we need to extend the `FROSBridgeSrvServer` class from `ROSBridgeSrvServer.h` file. We need to implement the constructor, `FromJson` and `CallBack` methods. 

## `FROSBridgeSrvServer` class

### Constructor
Service type and service name should be specified. See example: 

```cpp
FROSAddTwoIntsServer(FString Name):
    FROSBridgeSrvServer(Name, TEXT("beginner_tutorials/AddTwoInts")) { }
```

### `FromJson` method
This method is declared as a `TSharedPtr<FROSBridgeSrv::SrvRequest> FromJson(TSharedPtr<FJsonObject> JsonObject) const` function, which can convert a JsonObject to `SrvRequest` format. Just create a subclass instance and use `FromJson` method in `FROSBridgeSrv::SrvRequest` will be okay. See following example: 

```cpp
TSharedPtr<FROSBridgeSrv::SrvRequest> FromJson(TSharedPtr<FJsonObject> JsonObject) const override
{
    TSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Request> Request_ =
        MakeShareable(new FROSBridgeSrvRospytutorialsAddTwoInts::Request());
    Request_->FromJson(JsonObject);
    return TSharedPtr<FROSBridgeSrv::SrvRequest>(Request_);
}
```

### `CallBack` method
This method reads a `SrvRequest` instance and returns a `SrvResponse` instance. Downcasting will be required. ** Notice: This function will block the ROS message processing thread. ** 

```cpp
TSharedPtr<FROSBridgeSrv::SrvResponse> CallBack(TSharedPtr<FROSBridgeSrv::SrvRequest> Request) const override
{
    TSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Request> Request_ =
        StaticCastSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Request>(Request);

    int64 Sum = Request_->GetA() + Request_->GetB();
    UE_LOG(LogTemp, Log, TEXT("Service [%s] Server: Add Two Ints: %d + %d = %d"), *Name, Request_->GetA(), Request_->GetB(), Sum);

    return MakeShareable<FROSBridgeSrv::SrvResponse>
            (new FROSBridgeSrvRospytutorialsAddTwoInts::Response(Sum));
}
```

## Usage

Before connecting, create a `FROSBridgeSrvServer` subclass instance and add it to the handler: 
```cpp
// Add service server for /add_two_ints_2 service
ServiceServer = new FROSAddTwoIntsServer(TEXT("add_two_ints_2"));
Handler->AddServiceServer(ServiceServer);
```

Every time it receives new service calls it will call the `CallBack` function to get the response and send it back. 


