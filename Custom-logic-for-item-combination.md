FMGInvSys supports custom logic for item combination. In this article we'll take the demo video [here](https://vimeo.com/399417379) as an example, where combining two cubes of different types destroys both, and combining two cubes of same type returns a cylinder.

### C++ item core

To have custom logic when combining cubes, we need to first create a C++ subclass of `UFMGInvSysItemCore`, then create a blueprint subclass of the C++ subclass. Let's assume they are named `UCubeCore` and `BP_CubeCore`.

`UCubeCore` can be simple:

```cpp
UCLASS()
class FMGINVSYSDOCS_API UCubeCore : public UFMGInvSysItemCore
{
	GENERATED_BODY()

public:

	UPROPERTY( BlueprintCallable )
	FString GetCubeType() const { return CubeType; }
	
protected:

	UPROPERTY( EditInstanceOnly )
	FString CubeType;
	
};
```

### Function mapping in item combiner

We then need to map the array of source item classes, to a function that returns the combination result. 