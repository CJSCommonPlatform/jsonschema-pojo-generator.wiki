# Reference Schemas

## Definitions
The POJO generator supports definitions in a schema for example:

    {
      "$schema": "http://json-schema.org/draft-04/schema#",
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "recordId": {
          "$ref": "#/definitions/UUID"
        },
        "payByDate": {
          "$ref": "#/definitions/ZonedDateTime"
        },
        "lumpSumAmount": {
          "$ref": "#/definitions/money"
        }
      },
      "required": [
        "recordId",
        "payByDate",
        "lumpSumAmount"
      ],
      "definitions": {
        "UUID": {
          "type": "string",
          "pattern": "^[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}$"
        },
        "ZonedDateTime": {
          "type": "string",
          "pattern": "^[1|2][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]$"
        },
        "money": {
          "type": "number",
          "multipleOf": 0.01
        }
      }
    }

Will convert to the following Java Class:

    package uk.gov.justice.pojo.complex.schema;
    
    import java.io.Serializable;
    import java.lang.String;
    import java.math.BigDecimal;
    
    public class Record implements Serializable {
      private static final long serialVersionUID = 1L;
    
      private final BigDecimal lumpSumAmount;
    
      private final String payByDate;
    
      private final String recordId;
    
      public Record(final BigDecimal lumpSumAmount, final String payByDate, final String recordId) {
        this.lumpSumAmount = lumpSumAmount;
        this.payByDate = payByDate;
        this.recordId = recordId;
      }
    
      public BigDecimal getLumpSumAmount() {
        return lumpSumAmount;
      }
    
      public String getPayByDate() {
        return payByDate;
      }
    
      public String getRecordId() {
        return recordId;
      }
    }

## Converting definition to Class Type of UUID and ZonedDateTime

By adding Type Name Plugins to the Plugin Provider the generation of the Java Class can be changed to use specific or custom class types. See [[Plugin Generators|Plugin Generators]]

Two plugins are provided for Reference Schema Defintions:
* **UuidTypeNamePlugin** - Compares the end of the definition $ref value to the simple name of the UUID class.  If they match then replace the type with UUID.
* **ZonedDateTimeTypeNamePlugin** - Compares the end of the defintion $ref value to the simple name of the ZonedDateTime class.  If they match then replace the type with ZonedDateTime.

For example the same Schema above with the plugins enabled produces:

    package uk.gov.justice.pojo.complex.schema;
    
    import java.io.Serializable;
    import java.math.BigDecimal;
    import java.time.ZonedDateTime;
    import java.util.UUID;
    
    public class Record implements Serializable {
      private static final long serialVersionUID = 1L;
    
      private final BigDecimal lumpSumAmount;
    
      private final ZonedDateTime payByDate;
    
      private final UUID recordId;
    
      public Record(final BigDecimal lumpSumAmount, final ZonedDateTime payByDate, final UUID recordId) {
        this.lumpSumAmount = lumpSumAmount;
        this.payByDate = payByDate;
        this.recordId = recordId;
      }
    
      public BigDecimal getLumpSumAmount() {
        return lumpSumAmount;
      }
    
      public ZonedDateTime getPayByDate() {
        return payByDate;
      }
    
      public UUID getRecordId() {
        return recordId;
      }
    }