## Database

The database structure can be found as a [ER diagram here](https://github.com/Alt-Org/Altzone-Server?tab=readme-ov-file#db-schema)

## Database Standards (Encoding & Collation)
### 1. Character Set (UTF-8 vs utf8mb4)
* **Standard:** Full 4-byte UTF-8.
* **Details:** We use MongoDB, which natively stores all strings in BSON UTF-8. This is functionally equivalent to MySQL's `utf8mb4`.
* **Capability:** The system supports all Unicode characters, including emojis and special symbols, without extra configuration or risk of data loss.

### 2. Collation (Sorting Rules)
* **Standard:** Simple Binary Comparison (Default).
* **Behavior:** Sorting is based on character code points. Note that:
    * Sorting is **case-sensitive** (A-Z comes before a-z).
    * International characters (like Finnish/Swedish **å, ä, ö**) will sort *after* the letter **z**.
* **Localized Sorting:** For features requiring specific linguistic sorting, developers must explicitly implement a collation object in the Mongoose query:
    ```typescript
    { locale: 'fi', strength: 2 }
    ```

## API

API endpoints are described in a swagger file. The swagger is hosted [here](https://swagger.altzone.fi/). 
But you can also read the swagger file straight from the repository _dev_ branch [swagger folder](https://github.com/Alt-Org/Altzone-Server/blob/dev/swagger/swagger.json), 
it is 100% the latest version of the swagger.

The code API architecture diagram can be found [here](https://raw.githubusercontent.com/Alt-Org/Altzone-Server/refs/heads/main/doc/img/architecture/api_modules.svg).


## Code examples

There is an example endpoint containing the most used decorators, functions etc. as well as detailed explanations of Nest core concepts. 
The code can be found from the [characterClass folder](https://github.com/Alt-Org/Altzone-Server/tree/main/src/characterClass). 
It is advisable to use the code from this folder as example, since the code found in another folders might contain old and deprecated code.

If you need to find an example of authorization rules, 
the example rules for the [characterClass](https://github.com/Alt-Org/Altzone-Server/blob/main/src/authorization/rule/characterClassRules.ts) can be used.


## API logic diagrams

API has some complex processes and the logic of them can be found [here](https://github.com/Alt-Org/Altzone-Server/tree/main/doc/img)


## Release notes

The release notes, describing changes made in each API build, can be found [here](https://github.com/Alt-Org/Altzone-Server/tree/main/doc/release-notes) and swagger files of them [here](https://github.com/Alt-Org/Altzone-Server/tree/main/swagger/releases)