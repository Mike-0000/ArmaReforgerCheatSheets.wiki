### Define a RPC receiver:

[RplRpc(RplChannel.Reliable, RplRcver.Server)]
void RpcAsk_ExampleFunction(){
}


### Call to an RPC Receiver:

Rpc(RpcAsk_ExampleFunction, var1, var2);

