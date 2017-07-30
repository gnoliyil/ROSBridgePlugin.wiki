When subscribing to ROS topics, we need to extend the `FROSBridgeSubscriber` class in `ROSBridgeSubscriber.h` to support different types of messages. 

We need to implement four methods: 

## Constuctor
Topic type and topic name should be specified. 

```cpp
FROSStringSubScriber(FString Topic_) :
    FROSBridgeSubscriber(TEXT("std_msgs/String"), Topic_) { } 
```

## Destructor 
Destructors are required if you need to destroy dynamic allocated pointers etc. 

## `ParseMessage` 
`ParseMessage` is declared as a `FROSBridgeMsg* ParseMessage(TSharedPtr<FJsonObject> JsonObject) const` function, which is used to parse a `JsonObject` to a FROSBridgeMsg instance. Use `FromJson(JsonObject)` function from `FROSBridgeMsg` is recommended. Below is an example to parse a `std_string` message. 

```cpp
FROSBridgeMsg* ParseMessage(TSharedPtr<FJsonObject> JsonObject) const override
{
    FROSBridgeMsgStdmsgsString* StringMessage = new FROSBridgeMsgStdmsgsString();
    StringMessage->FromJson(JsonObject);
    return StringMessage;
}
```

### `CallBack`
The `CallBack` function is declared as a `void CallBack(FROSBridgeMsg* msg)` function. We need to first downcast the `msg` pointer to desired subclass type. See following example: 

```cpp
void CallBack(FROSBridgeMsg* msg) const override
{
    FROSBridgeMsgStdmsgsString* StringMessage = static_cast<FROSBridgeMsgStdmsgsString*>(msg);
    // do something
    UE_LOG(LogTemp, Log, TEXT("Message received! Content: %s"), *StringMessage->GetData());
    return;
}
```
