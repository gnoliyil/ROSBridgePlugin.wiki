To publish messages to ROS bridge, you need to first advertise the topic, then use handler's `PublishMsg` function to publish a certain ROS message. 

## Advertise the topic

Before connecting to the Websocket server, we need to add a `FROSBridgePublisher` instance and add it to the ROS handler. 

```cpp
    // Add publisher for /talker topic
    Publisher = new FROSBridgePublisher(TEXT("sensor_msgs/JointState"), TEXT("/talker"));
    Handler->AddPublisher(Publisher);
```

## Send message to the topic

We need to create an instance of FROSBridgeMsg's subclass and then publish it using the handler. The following example creates a `sensor_msgs/JointState` message and send it to the `/talker` topic. 

```cpp

    FROSBridgeMsgStdmsgsHeader header(GFrameCounter, FROSTime::Now(), TEXT("1"));
    TArray<FString> names = { TEXT("head"), TEXT("torso"), TEXT("gripper") };
    TArray<double > position, velocity, effort;
    for (int i = 0; i < 3; i++)
    {
        position.Add(FMath::FRandRange(0.0f, 5.0f));
        velocity.Add(FMath::FRandRange(0.0f, 5.0f));
        effort.Add(FMath::FRandRange(0.0f, 5.0f));
    }
    FROSBridgeMsgSensormsgsJointState *JointState
        = new FROSBridgeMsgSensormsgsJointState(header, names, position, velocity, effort);  
    // prepare JointState message class 

    Handler->PublishMsg(TEXT("/talker"), JointState); // publish message in handler
    delete JointState;
```