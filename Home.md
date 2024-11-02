
# Bulk Data

### Replicate a Variable
```
[RplProp()]
string exampleVariable;
```
### Define a RPC receiver:
```
[RplRpc(RplChannel.Reliable, RplRcver.Server)]
void RpcAsk_ExampleFunction(){ }
```
### Call to an RPC Receiver:
```
Rpc(RpcAsk_ExampleFunction, var1, var2);
```
### Get Player Controller (Running as a component on the Player Entity only!)
```
PlayerController player = GetGame().GetPlayerController();
```
### Get Chimera Character associated to Entity:
```
SCR_ChimeraCharacter char = SCR_ChimeraCharacter.Cast(pUserEntity);
```
### Input a component into replication
```
override void OnPostInit(IEntity owner)
	{
		super.OnPostInit(owner);
		SetEventMask(owner, EntityEvent.INIT);
		owner.SetFlags(EntityFlags.ACTIVE, true);
		RplComponent rpl = RplComponent.Cast(owner.FindComponent(RplComponent));
		if (rpl) 
		{
			rpl.InsertToReplication();
		}
	}		
```








## YOU CAN ONLY MAKE RPC CALLS FROM A PLAYER OWNED COMPONENT, YOU CANNOT MAKE AN RPC CALL FROM A NON-PLAYER ENTITY OWNED COMPONENT.
