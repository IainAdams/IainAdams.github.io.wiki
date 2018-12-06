## Supported Formats
* application/csv
* application/dw
* multipart/*
* application/flatfile
* application/java
* application/json
* application/octet-stream
* application/yaml
* application/xml
* application/xlsx
* application/x-www-form-urlencoded
* text/plain

## XML
### Attributes
== As Output == 

DWL

    data: {
        hub: "MUA",
        flight @(airline: payload.airline): {
            code: payload.toAirportCode 
        }
    }

== As Input == 

DWL

    {
      item: {
        type : payload.product.@type,
        name : payload.product.brand,
        attributes: payload.product.@
      }
    }

## Single Value Selector (.)
When used on an object it will return the property of the object. When used on an array it will return the property value for each object in the array.

## Functions/Lambdas

    var myFunc= (x: String) ->  x

    fun myFunc(x: String) = x

For functions with 2 parameters, an alternative syntax can be used.

#[contains(payload,max)]
#[payload contains "max"]

When using a series of functions, the last function in the chain is executed first

## Modules

import dasherize from dw::core::Strings

import dw::core::Strings

## Formatting

price as Number {format: "###.00"}
someDate as Date {format: "yyyyMMddHHmm" }

## Map

$$ = key
$ = value

    payload map {
    }

or explicit params

    payload map (object, index) -> {
    }