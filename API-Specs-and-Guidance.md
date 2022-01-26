
This captures the various API specifications and guidance that should be used for designing API.

## Error notification

API may choose to provide one or more of the following versions

1. `<API Name> <Return Type>` - This is simple version that does not return any error and tries it best to handle any internal errors (e.g. return nil or default value). This signature would typically be used for optional calls or scenario where caller is not interested in handling errors.
2. `<API Name>P <Return Type>` - This method uses `panic` to stop regular execution in case of an error. This signature can be used by callers that can not handle error but still want it to propagate up the stack
3. `<API Name>E (<Return type>, error)` - This signature clearly identifies and returns error used by caller to handle error.

## Interface Design


