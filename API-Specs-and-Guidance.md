This captures the various guidance that should be considered while designing API.

# Error handling

## Error notification

API may choose to provide one or more of the following versions

1. `<API Name> <Return Type>` - This is simple version that does not return any error and tries it best to handle any internal errors (e.g. return nil or default value). This signature would typically be used for optional calls or scenario where caller is not interested in handling errors.
2. `<API Name>P <Return Type>` - This method uses `panic` to stop regular execution in case of an error. This signature can be used by callers that can not handle error but still want it to propagate up the stack
3. `<API Name>E (<Return type>, error)` - This signature clearly identifies and returns error used by caller to handle error.

## Interface Design

The following guidance may be used to design features and API specs

### Small interface with supporting APIs

Each functionality is split across multiple interfaces each with < 4 closely related functions. The implementation(s) can implement one or more capabilities. Corresponding package functions are provided that accept the object of base type and then cast to function specific interface similar to how errors package uses `error` interface as base class but extends the capabilities through `wrap`, `As` using a combination of interface and function.

# Interface 

## Interface Factory

Any package that contains interfaces needs a way to allow external callers to provide new implementations of the interface to be passed. This can be achieved through a few patterns

1. Factory methods/implementations - provided as part of API signature or configured as package variable.
2. Choke Objects - Choke Objects that provide chained builders for creating new objects. e.g. func (kingdom *Kingdom) GetAnimalBuilder()

# API

## Read using write

Setting nil to 
