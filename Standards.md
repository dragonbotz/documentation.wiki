# Standards
This page covers all the project's standards such as coding standards and documentation standards.

# Documentation standards
For consistency reasons, please respect the following points:
- In diagrams:
  - Request method should be displayed in **bold**
    - Example: **GET** `/some/endpoint`: Object
  - Request data should be displayed in *italic* and between curly brackets. Also, the data should be named and typed
    - Example: **POST** `/some/endpoint` *{data: type}*
  - Request return type should be explicitly displayed 
    - Example: **GET** `/some/endpoint`: String
    - For more information about return type, please refer to [Return types](#return-types)

## Return types
Here is a set of standards return type we recommend you to use:
| Type | Description | Example |
|------|-------------|---------|
| int  | An integer type | **GET** `/player-collection/ticket/base` *{player_id: int}*: int
| String | A string type | **GET** `/portal/name` *{id: int}*: String |
| CustomType | A custom type | **GET** `/character/info` *{id: int}*: Character |