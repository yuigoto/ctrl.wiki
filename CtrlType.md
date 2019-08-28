### Object: `CtrlType`

Enum-like object with key/value pairs standing for the input types possible with a instance of `Ctrl`.

Property value ranges are used to define the following:
- **0 ~ 10**: Default input types;
- **11 ~ 20**: Aliases for default input types;
- **21 ~ 30**: Document types;
- **31 ~ N**: Other string types;

#### Properties

|Key|Value|
|---|-----|
|DEFAULT|0|
|SINGLE_OPTION|1|
|MULTIPLE_OPTION|2|
|DROPDOWN|3|
|TEXTAREA|4|
|BOOLEAN|5|
|PASSWORD|6|
|CHECKBOX_GROUP|11|
|RADIO_GROUP|12|
|CNPJ|21|
|CPF|22|
|PIS|23|
|CREDIT_CARD|31|
|EMAIL|32|
|PHONE|33|
|URL|34|