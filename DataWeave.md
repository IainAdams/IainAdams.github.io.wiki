## Supported Formats

application/csv
application/dw
multipart/*
application/flatfile
application/java
application/json
application/octet-stream
application/yaml
application/xml
application/xlsx
application/x-www-form-urlencoded
text/plain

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
