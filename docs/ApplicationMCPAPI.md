# \ApplicationMCPAPI

All URIs are relative to *https://localhost/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**McpV1**](ApplicationMCPAPI.md#McpV1) | **Post** /app/v1/mcp | The Neucore MCP server.



## McpV1

> string McpV1(ctx).MCPProtocolVersion(mCPProtocolVersion).McpMethod(mcpMethod).McpName(mcpName).Body(body).Execute()

The Neucore MCP server.



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/bravecollective/neucore-api-go"
)

func main() {
	mCPProtocolVersion := "mCPProtocolVersion_example" // string | The MCP protocol version for this request (e.g., \"2026-07-28\").
	mcpMethod := "mcpMethod_example" // string | Must mirror the JSON-RPC method in the request body (e.g., \"tools/list\", \"tools/call\", \"server/discover\").
	mcpName := "mcpName_example" // string | Required for tools/call and prompts/get: mirrors the tool or prompt name from the body. (optional)
	body := interface{}(987) // interface{} | JSON encoded MCP request body. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationMCPAPI.McpV1(context.Background()).MCPProtocolVersion(mCPProtocolVersion).McpMethod(mcpMethod).McpName(mcpName).Body(body).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationMCPAPI.McpV1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `McpV1`: string
	fmt.Fprintf(os.Stdout, "Response from `ApplicationMCPAPI.McpV1`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiMcpV1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mCPProtocolVersion** | **string** | The MCP protocol version for this request (e.g., \&quot;2026-07-28\&quot;). | 
 **mcpMethod** | **string** | Must mirror the JSON-RPC method in the request body (e.g., \&quot;tools/list\&quot;, \&quot;tools/call\&quot;, \&quot;server/discover\&quot;). | 
 **mcpName** | **string** | Required for tools/call and prompts/get: mirrors the tool or prompt name from the body. | 
 **body** | **interface{}** | JSON encoded MCP request body. | 

### Return type

**string**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

