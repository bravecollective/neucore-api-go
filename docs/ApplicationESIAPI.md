# \ApplicationESIAPI

All URIs are relative to *https://localhost/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**EsiAccessTokenV1**](ApplicationESIAPI.md#EsiAccessTokenV1) | **Get** /app/v1/esi/access-token/{characterId} | Returns an access token for a character and EVE login that is valid for at least 60 seconds.
[**EsiEveLoginCharactersV1**](ApplicationESIAPI.md#EsiEveLoginCharactersV1) | **Get** /app/v1/esi/eve-login/{name}/characters | Returns character IDs of characters that have an ESI token (including invalid) of an EVE login.
[**EsiEveLoginTokenDataV1**](ApplicationESIAPI.md#EsiEveLoginTokenDataV1) | **Get** /app/v1/esi/eve-login/{name}/token-data | Returns data for all valid tokens (roles are also checked if applicable) for an EVE login. This returns cached data, it does not check if the token is still valid.
[**EsiPostV1**](ApplicationESIAPI.md#EsiPostV1) | **Post** /app/v1/esi | See POST /app/v2/esi. The only difference are the return values in case of errors.
[**EsiPostV2**](ApplicationESIAPI.md#EsiPostV2) | **Post** /app/v2/esi | Same as GET /app/v2/esi, but for POST requests.
[**EsiV1**](ApplicationESIAPI.md#EsiV1) | **Get** /app/v1/esi | See GET /app/v2/esi. The only difference are the return values in case of errors.
[**EsiV2**](ApplicationESIAPI.md#EsiV2) | **Get** /app/v2/esi | Makes an ESI GET request on behalf on an EVE character and returns the result.



## EsiAccessTokenV1

> EsiAccessToken EsiAccessTokenV1(ctx, characterId).EveLoginName(eveLoginName).Execute()

Returns an access token for a character and EVE login that is valid for at least 60 seconds.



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
	characterId := int32(56) // int32 | The EVE character ID.
	eveLoginName := "eveLoginName_example" // string | Optional EVE login name, defaults to 'core.default'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiAccessTokenV1(context.Background(), characterId).EveLoginName(eveLoginName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiAccessTokenV1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiAccessTokenV1`: EsiAccessToken
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiAccessTokenV1`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**characterId** | **int32** | The EVE character ID. | 

### Other Parameters

Other parameters are passed through a pointer to a apiEsiAccessTokenV1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **eveLoginName** | **string** | Optional EVE login name, defaults to &#39;core.default&#39;. | 

### Return type

[**EsiAccessToken**](EsiAccessToken.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EsiEveLoginCharactersV1

> []int32 EsiEveLoginCharactersV1(ctx, name).Execute()

Returns character IDs of characters that have an ESI token (including invalid) of an EVE login.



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
	name := "name_example" // string | EVE login name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiEveLoginCharactersV1(context.Background(), name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiEveLoginCharactersV1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiEveLoginCharactersV1`: []int32
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiEveLoginCharactersV1`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**name** | **string** | EVE login name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiEsiEveLoginCharactersV1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**[]int32**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EsiEveLoginTokenDataV1

> []EsiTokenData EsiEveLoginTokenDataV1(ctx, name).Execute()

Returns data for all valid tokens (roles are also checked if applicable) for an EVE login. This returns cached data, it does not check if the token is still valid.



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
	name := "name_example" // string | EVE login name, 'core.default' is not allowed.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiEveLoginTokenDataV1(context.Background(), name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiEveLoginTokenDataV1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiEveLoginTokenDataV1`: []EsiTokenData
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiEveLoginTokenDataV1`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**name** | **string** | EVE login name, &#39;core.default&#39; is not allowed. | 

### Other Parameters

Other parameters are passed through a pointer to a apiEsiEveLoginTokenDataV1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]EsiTokenData**](EsiTokenData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EsiPostV1

> string EsiPostV1(ctx).EsiPathQuery(esiPathQuery).Body(body).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()

See POST /app/v2/esi. The only difference are the return values in case of errors.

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
	esiPathQuery := "esiPathQuery_example" // string | The ESI path and query string (without the datasource parameter).
	body := "body_example" // string | 
	neucoreEveCharacter := "neucoreEveCharacter_example" // string | The EVE character ID those token should be used. Has priority over the query parameter 'datasource' (optional)
	neucoreEveLogin := "neucoreEveLogin_example" // string | The EVE login name from which the token should be used, defaults to core.default. (optional)
	xCompatibilityDate := "xCompatibilityDate_example" // string | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. (optional)
	acceptLanguage := "acceptLanguage_example" // string |  (optional)
	datasource := "datasource_example" // string | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiPostV1(context.Background()).EsiPathQuery(esiPathQuery).Body(body).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiPostV1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiPostV1`: string
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiPostV1`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiEsiPostV1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **esiPathQuery** | **string** | The ESI path and query string (without the datasource parameter). | 
 **body** | **string** |  | 
 **neucoreEveCharacter** | **string** | The EVE character ID those token should be used. Has priority over the query parameter &#39;datasource&#39; | 
 **neucoreEveLogin** | **string** | The EVE login name from which the token should be used, defaults to core.default. | 
 **xCompatibilityDate** | **string** | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. | 
 **acceptLanguage** | **string** |  | 
 **datasource** | **string** | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. | 

### Return type

**string**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EsiPostV2

> string EsiPostV2(ctx).EsiPathQuery(esiPathQuery).Body(body).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()

Same as GET /app/v2/esi, but for POST requests.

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
	esiPathQuery := "esiPathQuery_example" // string | The ESI path and query string (without the datasource parameter).
	body := "body_example" // string | JSON encoded data.
	neucoreEveCharacter := "neucoreEveCharacter_example" // string | The EVE character ID those token should be used. Has priority over the query parameter 'datasource' (optional)
	neucoreEveLogin := "neucoreEveLogin_example" // string | The EVE login name from which the token should be used, defaults to core.default. (optional)
	xCompatibilityDate := "xCompatibilityDate_example" // string | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. (optional)
	acceptLanguage := "acceptLanguage_example" // string |  (optional)
	datasource := "datasource_example" // string | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiPostV2(context.Background()).EsiPathQuery(esiPathQuery).Body(body).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiPostV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiPostV2`: string
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiPostV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiEsiPostV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **esiPathQuery** | **string** | The ESI path and query string (without the datasource parameter). | 
 **body** | **string** | JSON encoded data. | 
 **neucoreEveCharacter** | **string** | The EVE character ID those token should be used. Has priority over the query parameter &#39;datasource&#39; | 
 **neucoreEveLogin** | **string** | The EVE login name from which the token should be used, defaults to core.default. | 
 **xCompatibilityDate** | **string** | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. | 
 **acceptLanguage** | **string** |  | 
 **datasource** | **string** | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. | 

### Return type

**string**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EsiV1

> string EsiV1(ctx).EsiPathQuery(esiPathQuery).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()

See GET /app/v2/esi. The only difference are the return values in case of errors.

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
	esiPathQuery := "esiPathQuery_example" // string | The ESI path and query string (without the datasource parameter).
	neucoreEveCharacter := "neucoreEveCharacter_example" // string | The EVE character ID those token should be used. Has priority over the query parameter 'datasource' (optional)
	neucoreEveLogin := "neucoreEveLogin_example" // string | The EVE login name from which the token should be used, defaults to core.default. (optional)
	xCompatibilityDate := "xCompatibilityDate_example" // string | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. (optional)
	acceptLanguage := "acceptLanguage_example" // string |  (optional)
	datasource := "datasource_example" // string | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiV1(context.Background()).EsiPathQuery(esiPathQuery).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiV1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiV1`: string
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiV1`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiEsiV1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **esiPathQuery** | **string** | The ESI path and query string (without the datasource parameter). | 
 **neucoreEveCharacter** | **string** | The EVE character ID those token should be used. Has priority over the query parameter &#39;datasource&#39; | 
 **neucoreEveLogin** | **string** | The EVE login name from which the token should be used, defaults to core.default. | 
 **xCompatibilityDate** | **string** | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. | 
 **acceptLanguage** | **string** |  | 
 **datasource** | **string** | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. | 

### Return type

**string**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EsiV2

> string EsiV2(ctx).EsiPathQuery(esiPathQuery).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()

Makes an ESI GET request on behalf on an EVE character and returns the result.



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
	esiPathQuery := "esiPathQuery_example" // string | The ESI path and query string (without the datasource parameter).
	neucoreEveCharacter := "neucoreEveCharacter_example" // string | The EVE character ID those token should be used. Has priority over the query parameter 'datasource' (optional)
	neucoreEveLogin := "neucoreEveLogin_example" // string | The EVE login name from which the token should be used, defaults to core.default. (optional)
	xCompatibilityDate := "xCompatibilityDate_example" // string | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. (optional)
	acceptLanguage := "acceptLanguage_example" // string |  (optional)
	datasource := "datasource_example" // string | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationESIAPI.EsiV2(context.Background()).EsiPathQuery(esiPathQuery).NeucoreEveCharacter(neucoreEveCharacter).NeucoreEveLogin(neucoreEveLogin).XCompatibilityDate(xCompatibilityDate).AcceptLanguage(acceptLanguage).Datasource(datasource).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationESIAPI.EsiV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EsiV2`: string
	fmt.Fprintf(os.Stdout, "Response from `ApplicationESIAPI.EsiV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiEsiV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **esiPathQuery** | **string** | The ESI path and query string (without the datasource parameter). | 
 **neucoreEveCharacter** | **string** | The EVE character ID those token should be used. Has priority over the query parameter &#39;datasource&#39; | 
 **neucoreEveLogin** | **string** | The EVE login name from which the token should be used, defaults to core.default. | 
 **xCompatibilityDate** | **string** | The ESI compatibility date. If omitted, the date that Neucore uses for all other purposes is used by default. | 
 **acceptLanguage** | **string** |  | 
 **datasource** | **string** | The EVE character ID those token should be used from the default login to make the ESI request. Optionally followed by a colon and the name of an EVE login to use an alternative ESI token. | 

### Return type

**string**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

