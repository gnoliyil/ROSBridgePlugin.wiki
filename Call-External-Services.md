To call external services, we need to extend the `FROSBridgeSrvClient` class from `ROSBridgeSrvClient.h`. 

Below is an example which implemented the service client of `AddTwoInts` services, which is described in [ROS tutorial](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient(python)).

```cpp 
// ROSAddTwoIntsClient.h
#pragma once

#include "ROSBridgeSrvClient.h"
#include "tutorial_srvs/AddTwoInts.h"

class FROSAddTwoIntsClient final : public FROSBridgeSrvClient
{
public:
    FROSAddTwoIntsClient(FString Name):
        FROSBridgeSrvClient(Name, TEXT("beginner_tutorials/AddTwoInts"))
    {

    }

    void CallBack(TSharedPtr<FROSBridgeSrv::SrvRequest> Request, TSharedPtr<FROSBridgeSrv::SrvResponse> Response) const override
    {
        TSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Request> Request_ =
            StaticCastSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Request>(Request);
        TSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Response> Response_=
            StaticCastSharedPtr<FROSBridgeSrvRospytutorialsAddTwoInts::Response>(Response);
        UE_LOG(LogTemp, Log, TEXT("Add Two Ints: %d + %d = %d"), Request_->GetA(), Request_->GetB(), Response_->GetSum());
    }
};
```

## Usage
Service client instances should be created in the beginning of the program. 

```cpp
// Add service client for /add_two_ints service
ServiceClient = new FROSAddTwoIntsClient(TEXT("add_two_ints"));
```

To call an external service, we need to first create the service request and response instances. The request instance should have arguments and the response could be empty. Then we call the `Handler->CallService` function. After the external service provider returns the result, the `CallBack` function in the `ServiceClient` will be called. See the following example: 

```cpp
int NumA = FMath::RandRange(1, 10000);
int NumB = FMath::RandRange(1, 10000);
TSharedPtr<FROSBridgeSrv::SrvRequest> Request = MakeShareable(new FROSBridgeSrvRospytutorialsAddTwoInts::Request(NumA, NumB));
TSharedPtr<FROSBridgeSrv::SrvResponse> Response = MakeShareable(new FROSBridgeSrvRospytutorialsAddTwoInts::Response());
UE_LOG(LogTemp, Log, TEXT("Call Service in Tick: %d + %d"), NumA, NumB);
Handler->CallService(ServiceClient, Request, Response);
```