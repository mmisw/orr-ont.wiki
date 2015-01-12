|                                  | ont                               | orr-ont                          |
| ---------------------------      |-----------------------------------|---------------------             |
| Request for latest version       | Converts from the versioned form  | Immediately returned             |
| Output formats                   | RDF/XML, N3                       | RDF/XML, N3, JSON-LD             |
| Request in other format          | Conversion always made            | Conversion only once then cached |
| Ontology versions stored in      | Versioned form                    | Un-versioned form                |
| Organization (authority) support | Very minimal                      | Supported                        |
| Authentication/Permissions       | Minimal                           | Supported                        |
| Main dependencies, database      | BioPortal, MySQL                  | MongoDB                          |
| Language/dispatch mechanism      | Java / Servlet                    | Scala / Scalatra                 |
