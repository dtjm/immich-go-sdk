# AdminConfigUploadDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MaxAge** | **int32** | Lifetime of an incomplete upload in seconds | 
**MaxAppendSize** | **NullableInt32** | Maximum content size of a single upload request in bytes | 
**MaxSize** | **NullableInt32** | Maximum upload size in bytes | 
**MinAppendSize** | **NullableInt32** | Minimum content size of a single upload request in bytes | 
**MinSize** | **int32** | Minimum size in bytes of an upload that is not sent in one request | 

## Methods

### NewAdminConfigUploadDto

`func NewAdminConfigUploadDto(maxAge int32, maxAppendSize NullableInt32, maxSize NullableInt32, minAppendSize NullableInt32, minSize int32, ) *AdminConfigUploadDto`

NewAdminConfigUploadDto instantiates a new AdminConfigUploadDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdminConfigUploadDtoWithDefaults

`func NewAdminConfigUploadDtoWithDefaults() *AdminConfigUploadDto`

NewAdminConfigUploadDtoWithDefaults instantiates a new AdminConfigUploadDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMaxAge

`func (o *AdminConfigUploadDto) GetMaxAge() int32`

GetMaxAge returns the MaxAge field if non-nil, zero value otherwise.

### GetMaxAgeOk

`func (o *AdminConfigUploadDto) GetMaxAgeOk() (*int32, bool)`

GetMaxAgeOk returns a tuple with the MaxAge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAge

`func (o *AdminConfigUploadDto) SetMaxAge(v int32)`

SetMaxAge sets MaxAge field to given value.


### GetMaxAppendSize

`func (o *AdminConfigUploadDto) GetMaxAppendSize() int32`

GetMaxAppendSize returns the MaxAppendSize field if non-nil, zero value otherwise.

### GetMaxAppendSizeOk

`func (o *AdminConfigUploadDto) GetMaxAppendSizeOk() (*int32, bool)`

GetMaxAppendSizeOk returns a tuple with the MaxAppendSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxAppendSize

`func (o *AdminConfigUploadDto) SetMaxAppendSize(v int32)`

SetMaxAppendSize sets MaxAppendSize field to given value.


### SetMaxAppendSizeNil

`func (o *AdminConfigUploadDto) SetMaxAppendSizeNil(b bool)`

 SetMaxAppendSizeNil sets the value for MaxAppendSize to be an explicit nil

### UnsetMaxAppendSize
`func (o *AdminConfigUploadDto) UnsetMaxAppendSize()`

UnsetMaxAppendSize ensures that no value is present for MaxAppendSize, not even an explicit nil
### GetMaxSize

`func (o *AdminConfigUploadDto) GetMaxSize() int32`

GetMaxSize returns the MaxSize field if non-nil, zero value otherwise.

### GetMaxSizeOk

`func (o *AdminConfigUploadDto) GetMaxSizeOk() (*int32, bool)`

GetMaxSizeOk returns a tuple with the MaxSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSize

`func (o *AdminConfigUploadDto) SetMaxSize(v int32)`

SetMaxSize sets MaxSize field to given value.


### SetMaxSizeNil

`func (o *AdminConfigUploadDto) SetMaxSizeNil(b bool)`

 SetMaxSizeNil sets the value for MaxSize to be an explicit nil

### UnsetMaxSize
`func (o *AdminConfigUploadDto) UnsetMaxSize()`

UnsetMaxSize ensures that no value is present for MaxSize, not even an explicit nil
### GetMinAppendSize

`func (o *AdminConfigUploadDto) GetMinAppendSize() int32`

GetMinAppendSize returns the MinAppendSize field if non-nil, zero value otherwise.

### GetMinAppendSizeOk

`func (o *AdminConfigUploadDto) GetMinAppendSizeOk() (*int32, bool)`

GetMinAppendSizeOk returns a tuple with the MinAppendSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinAppendSize

`func (o *AdminConfigUploadDto) SetMinAppendSize(v int32)`

SetMinAppendSize sets MinAppendSize field to given value.


### SetMinAppendSizeNil

`func (o *AdminConfigUploadDto) SetMinAppendSizeNil(b bool)`

 SetMinAppendSizeNil sets the value for MinAppendSize to be an explicit nil

### UnsetMinAppendSize
`func (o *AdminConfigUploadDto) UnsetMinAppendSize()`

UnsetMinAppendSize ensures that no value is present for MinAppendSize, not even an explicit nil
### GetMinSize

`func (o *AdminConfigUploadDto) GetMinSize() int32`

GetMinSize returns the MinSize field if non-nil, zero value otherwise.

### GetMinSizeOk

`func (o *AdminConfigUploadDto) GetMinSizeOk() (*int32, bool)`

GetMinSizeOk returns a tuple with the MinSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSize

`func (o *AdminConfigUploadDto) SetMinSize(v int32)`

SetMinSize sets MinSize field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


